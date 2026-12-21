# Pangolin Desktop View Elements

Pangolin Desktop uses css classes to define appearance and IDs to support scripting.

---

## chat_view.py

| Component | ID | CSS Classes |
|-----------|-----|-------------|
| ui.image (background) | `background-image` | `background-image` |
| ui.column (main) | `main-column` | `main-column` |
| ui.spinner | `spinner` | `busy-spinner` |
| ui.row (header) | `header-row` | `chat-header-row` |
| ui.button (settings) | `settings-btn` | `pd-button settings-button` |
| ui.label (session summary) | `session-summary-label` | `summary-label` |
| ui.column (chat area) | `chat-column` | `chat-column chat-scroll-container` |
| ui.row (upload row) | `upload-row` | `upload-row` |
| ui.upload | `file-add` | `file-add` |
| ui.select (voice) | `voice-select` | `voice-select` |
| ui.row (input row) | `chat-input-row` | `chat-input-row` |
| ui.button (attachment) | `attachment-btn` | `attachment-button` |
| ui.button (STT/STS) | `sts-btn` | `sts-button` |
| ui.textarea | `input-box` | `chat-input-text-area` |
| ui.button (send) | `send-btn` | `pd-button send-button` |
| ui.button (stop) | `stop-btn` | `pd-button stop-button` |

### Dynamic elements (no ID set)

| Component | ID | CSS Classes |
|-----------|-----|-------------|
| ui.expansion (tool calls) | — | `tool-call-accordian` |
| ui.markdown (tool calls) | — | `pd-markdown tool-call-message` |
| ui.expansion (thinking) | — | `thinking-accordian` |
| ui.markdown (thinking) | — | `pd-markdown thinking-message` |
| ui.markdown (replying) | — | `pd-markdown assistant-message` |
| ui.markdown (error) | — | `pd-markdown error-message` |
| ui.card (user image container) | — | `user-image-container` |
| ui.image (user image) | — | `user-image` |
| ui.image (user thumbnail) | — | `user-image-thumbnail` |
| ui.markdown (user message) | — | `pd-markdown user-message` |

---

## settings_view.py

| Component | ID | CSS Classes |
|-----------|-----|-------------|
| ui.dialog | `settings-dialog` | `pd-dialog settings-dialog` |
| ui.column (main) | `settings-main-column` | `settings-main-column` |
| ui.row (button row) | `settings-btn-row` | `settings-buttons-row` |
| ui.button (load config) | `load-config-btn` | `pd-button load-button` |
| ui.button (save config) | `save-config-btn` | `pd-button save-button` |
| ui.button (apply config) | `apply-config-btn` | `pd-button apply-button` |
| ui.button (close settings) | `close-settings-btn` | `pd-button close-settings-button` |
| ui.tabs | `settings-tabs` | `pd-tabs` |
| ui.tab (API) | `api-tab` | `pd-tab api-tab` |
| ui.tab (Memory) | `memory-tab` | `pd-tab memory-tab` |
| ui.tab (Skills) | `skills-tab` | `pd-tab skill-tab` |
| ui.tab (Toolbox) | `toolbox-tab` | `pd-tab toolbox-tab` |
| ui.tab (Guardrail) | `guardrail-tab` | `pd-tab guardrail-tab` |
| ui.tab_panel (API) | `api-tab-panel` | `pd-tab-panel api-tab-panel` |
| ui.tab_panel (Memory) | `memory-tab-panel` | `pd-tab-panel memory-tab-panel` |
| ui.tab_panel (Skills) | `skills-tab-panel` | `pd-tab-panel skill-tab-panel` |
| ui.tab_panel (Toolbox) | `toolbox-tab-panel` | `pd-tab-panel toolbox-tab-panel` |
| ui.tab_panel (Guardrail) | `guardrail-tab-panel` | `pd-tab-panel guardrail-tab-panel` |

---

## api_settings_form.py

| Component | ID | CSS Classes |
|-----------|-----|-------------|
| ui.column | `settings-column` | `settings-column api-settings-column` |
| ui.input (session name) | `name-input` | `param-input session-name-input` |
| ui.select (API) | `api-select` | `param-input api-select` |
| ui.input (URL) | `url-input` | `param-input url-input` |
| ui.select (key) | `key-select` | `param-input key-select` |
| ui.select (model) | `model-select` | `param-input model-select` |
| ui.textarea (system prompt) | `system-prompt-input` | `param-input system-prompt-input` |
| ui.input (max tokens) | `max-tokens-input` | `param-input max-tokens-input` |
| ui.input (max rounds) | `max-rounds-input` | `param-input max-rounds-input` |
| ui.textarea (api kwargs) | `api-kwargs-input` | `param-input api-kwargs-input` |

---

## guardrail_settings_form.py

| Component | ID | CSS Classes |
|-----------|-----|-------------|
| ui.column | `guardrail-settings-column` | `settings-column guardrail-settings-column` |
| ui.select (guardrail) | `guardrail-select` | `param-input guardrail-select` |
| ui.input (dynamic params) | — | `param-input` |

---

## memory_settings_form.py

| Component | ID | CSS Classes |
|-----------|-----|-------------|
| ui.column | `memory-settings-column` | `settings-column memory-settings-column` |
| ui.select (memory manager) | `memory-select` | `param-input memory-select` |
| ui.input (dynamic params) | — | `param-input` |
| ui.button (new uuid) | `new-uuid-btn` | `pd- button new-uuid-btn` |

---

## skills_settings_form.py

| Component | ID | CSS Classes |
|-----------|-----|-------------|
| ui.column | `skill-settings-column` | `settings-column skills-settings-column` |
| ui.select (skill manager) | `skill-select` | `param-input skills-select` |
| ui.input (dynamic params) | — | `param-input` |

---

## toolbox_settings_form.py

| Component | ID | CSS Classes |
|-----------|-----|-------------|
| ui.column | `toolbox-settings-column` | `settings-column toolbox-settings-column` |
| ui.select (toolbox) | `toolbox-select` | `param-input toolbox-select` |
| ui.input (dynamic params) | — | `param-input` |

---

## choices_dialog.py

| Component | ID | CSS Classes |
|-----------|-----|-------------|
| ui.dialog | `choices-dialog` | `pd-dialog choices-dialog` |
| ui.column | `choices-column` | `choices-column` |
| ui.label | `choices-label` | `choices-label` |
| ui.select | `choices-selector` | `param-input choices-select` |
| ui.row (button row) | `choices-btn-row` | `choices-dialog-row` |
| ui.button (delete) | `delete-btn` | `pd-button delete-button` |
| ui.button (confirm) | `confirm-btn` | `pd-button confirm-button` |
| ui.button (cancel) | `cancel-btn` | `pd-button cancel-button` |

---

## confirm_dialog.py

| Component | ID | CSS Classes |
|-----------|-----|-------------|
| ui.dialog | `confirm-dialog` | `pd-dialog confirm-dialog` |
| ui.column | `confirm-column` | `confirm-column` |
| ui.markdown | `confirm-msg-markdown` | `pd-markdown confirm-markdown` |
| ui.row (button row) | `confirm-btn-row` | `confirm-dialog-row` |
| ui.button (yes) | `confirm-yes-btn` | `pd-button yes-button` |
| ui.button (no) | `confirm-no-btn` | `pd-button no-button` |

---
