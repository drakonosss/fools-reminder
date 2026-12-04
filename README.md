# Fools Reminder + Study Hub

Self-contained Fools Reminder and Study Hub web application with three transparent VP9 Alpha meme-cat side-tab mascots (**SCUBE**, **SUSSYCAT**, and **UIIAGHH**) and four synchronized playback modes.

## Included Files

- `index.html` — Complete Fools Reminder + Study Hub application (HTML, CSS, and JavaScript).
- `first cat.webm` — **SCUBE** transparent VP9 Alpha WebM (`432×540`, 60 FPS, silent).
- `second cat.webm` — **SUSSYCAT** transparent VP9 Alpha WebM (`432×540`, 60 FPS, silent).
- `third cat.webm` — **UIIAGHH** transparent VP9 Alpha WebM (`432×540`, 60 FPS, silent).

## Mascot Playback Modes

Shared across both Fools Reminder Settings and Study Hub Settings (`localStorage` key: `fools-reminder-mascot-playback-mode-v1`):

1. **All Three Cats — Sequential Loop** (`SCUBE → SUSSYCAT → UIIAGHH → repeat`)
2. **SCUBE — Individual Loop**
3. **SUSSYCAT — Individual Loop**
4. **UIIAGHH — Individual Loop**

## GitHub Pages Deployment

1. Upload the contents of `fools-reminder/` (`index.html`, `first cat.webm`, `second cat.webm`, `third cat.webm`, `README.md`) to your GitHub repository (root or `/docs`, or in a `fools-reminder/` subdirectory).
2. Enable **Settings → Pages** in your GitHub repository.
3. Open your published GitHub Pages URL (`https://<username>.github.io/<repo>/`). All video assets resolve via relative URLs with no server configuration required.
