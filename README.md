# Playwright Automation Plan (Chrome, Production-Ready)

## Objective

Build a Python + Playwright automation that drives the Copilot Chat website to send prompts, start new chats, optionally upload files, and read responses. It must support two auth modes, anti-bot hygiene, robust logging, and tests. The target page is:

const copilot_chat_webpage = "https://copilot.microsoft.com/chats"

Browser: Google Chrome (not Edge). Use Playwright channel="chrome" and/or CDP to attach to an existing Chrome session.

## Guardrails and assumptions

- Respect site Terms of Use. This project is for personal testing/QA/automation within allowed boundaries. Do not overload the service.
- Some actions may require manual login for cookie capture.
- Selectors can change; the agent must discover actual DOM markers during implementation.
- Prefer non-headless runs for reliability; headless may work but is out-of-scope for the first milestone.

## Deliverables

- Python package with modular code (auth, chat, antibot, utils) and CLI entrypoint.
- Config-driven behavior (YAML/env) with Chrome as the browser.
- Two authentication modes: cookie storage_state and attach-to-open-Chrome via CDP.
- Page Object Model for core chat actions: new chat, prompt, response read, file upload.
- Anti-bot heuristics + fallbacks (delays, header/UA rotation, optional proxy).
- Logging, screenshots, and Playwright traces on failure.
- Pytest smoke tests for both auth modes.

## Tech stack

- Python 3.11+
- Playwright Python
- PyYAML for config
- Tenacity (or custom) for retries/backoff
- PyTest for tests

## Project structure

```
src/
   config.py                 # load/validate settings
   main.py                   # CLI entrypoint
   utils/
      logging.py              # structured logging
      retry.py                # retry/backoff utilities
      playwright.py           # context/browser factory, tracing helpers
   auth/
      cookie.py               # storage_state management
      attach.py               # connect_over_cdp to Chrome
   antibot/
      human.py                # human-like delays, mouse moves
      rotate.py               # UA/headers/proxy selection
      detect.py               # detection heuristics
      fallback.py             # fallback policy execution
   chat/
      page_objects.py         # locators + high-level actions
      prompts.py              # prompt flows
      upload.py               # file upload helper
config/
   config.yaml               # default configuration
   headers.json              # optional UA/header pools
   proxies.txt               # optional proxy pool
tests/
   test_cookie_mode.py
   test_attach_mode.py
artifacts/                  # traces, screenshots, logs (runtime-generated)
requirements.txt            # dependencies
README.md                   # this plan + usage
```

## Config schema (config/config.yaml)

```
mode: cookie   # cookie | attach
targetUrl: "https://copilot.microsoft.com/chats"
browser:
   channel: chrome           # enforce Google Chrome
   headless: false
   viewport: { width: 1366, height: 850 }
   proxy: null               # optional: http://user:pass@host:port
   userAgentPool: []         # or use config/headers.json
storageStatePath: ./.auth/storage_state.json
attach:
   cdpUrl: "http://localhost:9222"  # Chrome remote debugging URL
   profileHint: "Default"            # optional, for tab discovery
antiBot:
   minDelayMs: 120
   maxDelayMs: 650
   jitterTyping: true
   mouseMove: true
   rotateHeaders: true
   rotateProxyOnBlock: false
   maxRetries: 3
chat:
   newConversationStrategy: clickNewTopic  # clickNewTopic | prependForgetInstruction
   forgetInstruction: "Please ignore previous context."
   defaultTimeoutMs: 30000
logging:
   level: INFO
   artifactsDir: ./artifacts
   trace: on-failure        # always | on-failure | never
   screenshots: on-failure  # steps | on-failure | never
```

## Implementation playbook (for the AI agent)

1. Environment setup (Windows, Chrome)

- Create a Python venv, install dependencies, then install Playwright browsers. Use channel="chrome" for launches.
- Optional: Install Chrome if missing and confirm the executable path.

2. DOM reconnaissance (extract selectors)

- Navigate to the target page and record robust selectors. Prefer:
  - data-testid, aria-label, role selectors, or stable IDs/classes.
  - Playwright locators like role=button[name="New topic"], placeholder=, getByLabel, getByRole.
- Minimal selector inventory to capture:
  - New chat/New topic button
  - Prompt input (textarea or contenteditable)
  - Send/Submit button (if needed; sometimes Enter suffices)
  - Response container/bubbles and a signal for “stream finished”
  - Attachment/upload button and underlying input[type=file]
  - Any captcha/robot/rate-limit message elements
  - Sign-in prompts or session-expired banners
  - Loading spinners/selectors to await network idle or stable state
- Save findings as constants in chat/page_objects.py with comments referencing the DOM evidence (text, attributes).

3. Authentication modes

- Cookie mode (storage_state):
  - If storage_state.json exists: load it into a fresh browser context.
  - Else: launch Chrome (channel="chrome"), open target page, pause for manual login (print instructions), verify login success, save storage_state to storageStatePath.
- Attach-to-open-Chrome:
  - Start Chrome with remote debugging port and user profile.
  - Connect via playwright.chromium.connect_over_cdp(cdpUrl).
  - Enumerate targets; attach to an existing tab with the target origin, or open a new tab and navigate.

4. Browser/context factory (utils/playwright.py)

- create_context(settings, headers?):
  - Launch with channel="chrome", headless per config, viewport, proxy.
  - Rotate headers/UA per session if enabled; set extraHTTPHeaders.
  - add_init_script to align navigator.language and optional fingerprint hygiene.
  - Return context and page already navigated to targetUrl.
- Tracing/screenshot helpers:
  - Start/stop trace per run (per config).
  - Step-level screenshots on demand.

5. Page Objects (chat/page_objects.py)

- go_to_chat(page): ensure navigation and ready state (wait for prompt input visible and enabled).
- click_new_topic(page): click New topic/new chat; wait for prompt box to be empty and the UI ready.
- type_prompt(page, text): use human-like typing with jitter and occasional pauses.
- send_prompt(page): press Enter or click send; ensure the request started.
- read_response(page, timeoutMs): wait until streaming completes (spinner gone or last message stabilized) and return full text.
- attach_file(page, path): click attach, set_input_files, and confirm UI shows the file before sending.

6. Prompt flow (chat/prompts.py)

- If newConversationStrategy==clickNewTopic: invoke click_new_topic before sending.
- Else: prepend forgetInstruction to the user prompt.
- Sequence: go_to_chat → new-topic/forget → type_prompt → send_prompt → read_response → capture artifacts.

7. Anti-bot detection and fallback

- detect.py heuristics:
  - Captcha/robot challenge present (keywords/selectors)
  - Rate-limited/too many requests/try again later
  - Session expired/sign-in required
  - Perpetual spinner/no response for N seconds
- fallback.py policy (tiered):
  - T1: increase delays, refresh page, retry once
  - T2: rotate headers/UA, new context, retry
  - T3: rotate proxy (if configured), retry
  - T4: abort with diagnostics

8. Human-like behavior (antibot/human.py)

- Random per-keystroke delays between minDelayMs and maxDelayMs.
- Occasional mouse movements and a slight scroll; randomized click offsets.
- Minor viewport variation at startup.

9. Logging and artifacts

- Structured logs (timestamp, level, step, selector used, durations).
- On failure: screenshot, HTML snapshot, Playwright trace.zip in artifacts/ with a timestamped subfolder.

10. Error handling and retries

- Wrap key steps with retries using exponential backoff (tenacity or custom utils/retry.py).
- Raise typed exceptions (AuthError, BlockedError, TimeoutError) with evidence.

11. Tests (pytest)

- test_cookie_mode_smoke: ensure a non-empty response to a short prompt with existing storage_state.
- test_attach_mode_smoke: connect to Chrome via CDP, ensure a non-empty response.
- Mark long tests as slow; avoid rapid-fire prompts to respect rate limits.

## Chrome-specific notes (Windows PowerShell)

Optional commands (documentation):

```powershell
# Create venv and install
py -3.11 -m venv .venv ; .\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install playwright pytest tenacity pyyaml
python -m playwright install

# Start Chrome with remote debugging (close Chrome first)
$chrome = "${env:ProgramFiles}\Google\Chrome\Application\chrome.exe"
& $chrome "--remote-debugging-port=9222" "--profile-directory=Default" "https://copilot.microsoft.com/chats"
```

In code, use channel="chrome" when launching, or connect_over_cdp("http://localhost:9222") for attach mode.

## Selector discovery checklist (acceptance criteria)

- [ ] Stable locator for New chat/New topic
- [ ] Stable locator for prompt input
- [ ] Send mechanism (Enter key or send button)
- [ ] Response container detection and “stream finished” condition
- [ ] Attachment flow (button + file input)
- [ ] Captcha/robot/rate-limit selector(s)
- [ ] Session-expired/sign-in prompts
- [ ] Loading/spinner selector

## Risks and mitigations

- Selector churn → Use role/aria/data-testid; keep selectors centralized.
- Anti-bot friction → Slow down, vary behavior, keep sessions stable, use real Chrome.
- Authentication expiry → Refresh storage_state occasionally; attach mode as backup.
- Network flakiness → Retries with backoff; capture diagnostics.

## Definition of Done (DoD)

- CLI runs in both modes (cookie, attach) and can:
  - Start a new chat or prepend forget instruction
  - Send a prompt and read back a non-empty response
  - Optionally upload a file and submit
  - Produce artifacts on failure
- Tests pass locally with documented setup steps.
- Configurable via config.yaml without code changes.

## Next actions for the AI agent

1. Scaffold the project structure above and add requirements.txt.
2. Implement config loader and logging utilities.
3. Implement cookie auth (with first-run manual login + storage_state save).
4. Implement Chrome attach via CDP and tab discovery.
5. Perform DOM reconnaissance, add selectors to page_objects.py.
6. Implement prompt flow and response reading; add human-like typing.
7. Add detection/fallback logic for common block/limit cases.
8. Implement file upload.
9. Add pytest smoke tests for both modes.
10. Document run steps in this README and verify end-to-end.

— End of plan —
