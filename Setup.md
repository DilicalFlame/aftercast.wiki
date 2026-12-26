# Setup

## 1. Home folder

[[The app|App]] makes it by itself, in `aftercast` in your user folder, and its welcome page goes through the steps below. To choose another folder, from a terminal:

```powershell
aftercast init --home P:\Streams
setx AFTERCAST_HOME P:\Streams      # then open a new terminal
```

This writes `aftercast.toml` (config), templates and state folders. Edit
`aftercast.toml` for your channel, links and OBS scene names.

## 2. YouTube access (Google Cloud, once)

aftercast has no server and no shared Google app. You create a small Google Cloud project of your own, and the credentials stay on your computer (the sign-in token goes to Windows Credential Manager). It takes about ten minutes and is free.

1. **Project and API.** In the [Google Cloud console](https://console.cloud.google.com) create a project (any name), then open APIs & Services, Library, and enable **YouTube Data API v3**.
2. **Consent screen.** Open **Google Auth Platform** and fill in branding: an app name, your email as support contact and developer contact. Choose audience **External**.
3. **Scope.** Under Data Access add exactly one scope, `https://www.googleapis.com/auth/youtube.force-ssl`. It is marked sensitive, which is expected. aftercast asks for nothing else (see [Privacy](https://github.com/DilicalFlame/aftercast/blob/main/PRIVACY.md)).
4. **Test user.** Under Audience add the Google account that owns your YouTube channel.
5. **Publish app.** On the Audience page press **Publish app** so the status reads **In production**. While it says **Testing**, Google expires the sign-in after about 7 days. You do not need to submit the app for verification. Verification is only for apps with many users, and you will be the only one.
6. **OAuth client.** Under Clients create a client of type **Desktop app**, download its JSON and save it as `<home>\state\client_secret.json` (for example `P:\Streams\state\client_secret.json`).
7. **Sign in.** In the app: **Choose your Google key** on the welcome page (it copies the file for you), then **Sign in with Google**. From a terminal:

   ```powershell
   aftercast auth login    # a browser opens
   aftercast auth status   # your channel and today's quota
   ```

   Google shows **Google hasn't verified this app**. That is expected for your own project: choose **Advanced**, then **Go to (your app name) (unsafe)**, tick the YouTube permission and continue.

**Quota.** YouTube gives a project 10,000 units a day, reset at midnight Pacific Time. Reading chat costs 5 units per connection, a chat reply 20, a description push around 50. A five hour stream with an active chat uses roughly 2,000 to 3,000 units. `aftercast auth status` shows what is left.

### Troubleshooting sign-in

| What you see | Cause and fix |
|---|---|
| `Error 403: access_denied`, "has not completed the Google verification process" | The account you signed in with is not a test user. Add it under Audience, or sign in with the channel's account |
| Sign-in worked, then fails after about a week | The app is still in **Testing**. Press **Publish app**, delete the token with `aftercast auth logout` and sign in again |
| `invalid_client` or "client secret not found" | The JSON is missing at `<home>\state\client_secret.json`, or the client is not of type **Desktop app**. Create a new Desktop client |
| `accessNotConfigured` or "API has not been used" | YouTube Data API v3 is not enabled in the project the client belongs to |
| `quotaExceeded` | The daily 10,000 units are used up. It resets at midnight Pacific, or you can request more quota in the Google Cloud console |
| Browser says the account has no YouTube channel | Pick the Google account (or brand account) that owns the channel in the account chooser |
| Clock or token errors | `aftercast doctor` shows clock skew and keyring status. Sync your Windows clock |

Home screen checks (`aftercast doctor`) show YouTube sign-in status too. To remove access later run `aftercast auth logout` and revoke it at <https://myaccount.google.com/permissions>.

## 3. OBS (30.2 or newer)

1. **Tools > WebSocket Server Settings**: enable the server (port 4455) with authentication.
2. Store the password: on the welcome page or in **Settings, OBS**, with `aftercast auth obs`, or as `[obs].password = "env:OBS_PASSWORD"`.
3. Create the scenes named in `[obs.scenes]` (defaults: `Code`, `BRB`, `Privacy`,
   `Starting Soon`, `Ending`).


## 4. Who writes down your words

Either is enough. The choice is made per project in **Prepare**, or for everything in **Settings, After a stream**.

| | Groq | This computer |
|---|---|---|
| Needs | A key from [console.groq.com](https://console.groq.com/keys), put in **Settings, Keys and privacy** or in a project's **Prepare** | An NVIDIA card and a few GB, once |
| Leaves your computer | The sound and its words (see [Privacy](https://github.com/DilicalFlame/aftercast/blob/main/PRIVACY.md)) | Nothing |

Groq is the default. Keys are kept in Windows Credential Manager.

### The local models

In the app: **Download** on the welcome page or in **Settings, This computer**. From a terminal:

```powershell
winget install astral-sh.uv
aftercast setup
```

Installs everything that runs on your own GPU under `<home>\tools`: Python, faster-whisper
and the Whisper model, OCR, and, as the config asks for them, the correction model
(`post.correct`, `post.emotion`), the voice separation models (`post.clean`, on by default,
about 280 MB) and the tone of voice model (`post.voice`). Voice separation and tone of voice
share their own Python with CUDA PyTorch in `<home>\tools\voice`. Rerun `setup` after
changing these settings; what is already installed is kept. Only the NVIDIA driver is needed
from outside. Details: [[Post stream]].

If you use [Ultimate Vocal Remover](https://github.com/Anjok07/ultimatevocalremovergui), its
models can be copied instead of downloaded. Copy `1_HP-UVR.pth` (from `models\VR_Models`),
`UVR-MDX-NET-Inst_HQ_3.onnx` (from `models\MDX_Net_Models`), and `htdemucs.yaml` with
`955717e8-8726e21a.th` (from `models\Demucs_Models\v3_v4_repo`) into
`<home>\tools\models\uvr` before running `setup`. UVR is usually installed in
`%LOCALAPPDATA%\Programs\Ultimate Vocal Remover`.

## 5. Check

```powershell
aftercast doctor
```

Shows config, tools, the transcriber and CUDA, OCR, the correction model, voice separation
(`cleaner`), clock skew, keyring and OBS status. Missing models only matter for
post-processing ([[Post stream]]).


Next: [[Overlays]] (optional), then [[Usage]].
