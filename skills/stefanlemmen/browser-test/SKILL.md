---
name: browser-test
description: Lean claude-in-chrome workflow that keeps screenshots and page trees out of the main context. Use before any claude-in-chrome browser work, such as testing a page or flow, checking a UI change in the browser, or reproducing a bug in the browser.
---

Browser output is the heaviest thing in a session: one screenshot or full `read_page` can outweigh the whole task. Keep it in a subagent, and inside the subagent prefer **text probes** over **pixels**.

## 1. Dispatch

Hand the browser work to a `general-purpose` subagent via the Agent tool, started with a fresh context window (not a fork of this conversation), with `model: "haiku"` and `effort: "high"`. The prompt carries:

- the URL (for local work: confirm the dev server is up first, e.g. `curl -sI localhost:3000`)
- the flow to run and the **expectations** to check, each one a concrete observable ("success message visible", "no console errors", "form resets")
- the **Probe rules** below, copied in full
- the **Report** format below

Done when the subagent has been dispatched with every expectation stated as something checkable.

## 2. Probe rules (for the subagent)

Order of preference, cheapest first:

1. **`javascript_tool`** for every check: return the smallest value that answers it, e.g. `document.querySelector('[role=status]')?.textContent`, `!!document.querySelector('form[aria-invalid]')`, `getComputedStyle(el).display`.
2. **`find`** to locate an element and get a `ref`; click, hover and `scroll_to` by `ref`.
3. **`read_page`** only scoped: `filter: "interactive"`, `depth: 5`, `max_chars: 4000`, or `ref_id` for one section.
4. **`read_console_messages`** with a `pattern` (e.g. `"error|warn"`) and **`read_network_requests`** filtered to the endpoint under test.
5. **Screenshots** as the last resort, and only for visual questions (layout, overlap, styling) or to diagnose a failed text probe. Always `scale: 0.5`, or `zoom` on the region in question.

Chain predictable steps in **`browser_batch`** (navigate, click, type, submit, probe) and put any screenshot at the end of the batch, never between steps.

**Keyboard checks** (Tab order, key presses, `:focus`) need a focused window: Chrome can open the tab in the background, where real keypresses never land. After navigating, gate on `javascript_tool`: `document.visibilityState === 'visible' && document.hasFocus()`. When it returns `false`, mark the keyboard expectations `blocked` and finish the rest.

**Chrome quirks:**

- A new tab opens on `chrome://newtab`, where `computer wait` fails: navigate first.
- Console and network tracking start at the first `read_console_messages` / `read_network_requests` call: call each once before the action you want to capture.
- 1Password's inline menu can overlay form fields on localhost: fill fields with `form_input` or `javascript_tool` instead of typing.

Done when every expectation has a pass, fail or blocked backed by a probe result.

## 3. Report (subagent returns exactly this)

```
RESULT: pass | fail | blocked
- <expectation>: pass | fail | blocked: <probe evidence, one line>
CONSOLE: <errors, or "clean">
FAILURE SCREENSHOT: <path from save_to_disk, only on fail, else omit>
```

Relay the report to the user. On a failure, fix the code and re-dispatch the same expectations until `RESULT: pass`. On `blocked`, ask the user to click the Chrome window, then re-dispatch the blocked expectations.
