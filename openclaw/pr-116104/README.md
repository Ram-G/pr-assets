# OpenClaw PR #116104 browser proof

These artifacts demonstrate the focused-composer pointer activation regression and
the behavior of the proposed fix in
[openclaw/openclaw#116104](https://github.com/openclaw/openclaw/pull/116104).

All captures use a synthetic Playwright-driven Gateway. They contain no production
endpoint, IP address, credential, account data, or private conversation content.

## Tested revisions

- Current-main baseline: `97d374b357ebe2d389a9d512d70e689fd1af85cb`
- Pull-request head: `d2d6533761cca678b9c2e319407649504e7696b9`

## Results

| Scenario | Revision | Inspectable result | Recording |
| --- | --- | --- | --- |
| Narrow viewport, touch Send (baseline) | `97d374b357e` | Pointer-induced focus loss moves the action by 48 px; `chat.send=0`; draft remains | [WebM](baseline-narrow-touch.webm) |
| Narrow viewport, touch Send then Stop | `d2d6533761cc` | Send emits `chat.send=1`; Stop emits `chat.abort=1`; focused layout remains at 0 px inset | [WebM](fixed-narrow-touch.webm) |
| Wide desktop, mouse and keyboard | `d2d6533761cc` | Mouse Send emits `chat.send=1`; keyboard Stop emits `chat.abort=1`; keyboard Send increments to `chat.send=2` | [WebM](fixed-wide-controls.webm) |

## Screenshots

### Baseline failure

Before touch activation:

![Baseline before touch activation](baseline-before.png)

After the cancelled activation:

![Baseline cancelled activation](baseline-cancelled.png)

### Exact-head narrow touch behavior

After Send:

![Fixed narrow touch Send](fixed-narrow-send.png)

After Stop:

![Fixed narrow touch Stop](fixed-narrow-stop.png)

### Exact-head wide desktop and keyboard controls

After wide-layout mouse Send:

![Fixed wide-layout mouse Send](fixed-wide-mouse-send.png)

After keyboard Stop:

![Fixed wide-layout keyboard Stop](fixed-wide-keyboard-stop.png)

After keyboard Send:

![Fixed wide-layout keyboard Send](fixed-wide-keyboard-send.png)

