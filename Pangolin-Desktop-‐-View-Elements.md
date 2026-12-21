# Pangolin Desktop View Elements

Pangolin Desktop uses css classes to define appearance and IDs to support scripting.

---

## chat_view.py

| Component | ID | CSS Classes |
|-----------|-----|-------------|
| ui.image (background) | `background-image` | `background-image` |
| ui.column (main) | `main-column` | `main-column` |
| ui.spinner | `spinner` | `absolute-center` |
| ui.row (header) | — | `chat-header-row` |
| ui.button (settings) | `settings-btn` | `pd-button settings-button` |
| ui.label (session summary) | `session-summary-label` | — |
| ui.column (chat area) | `chat-column` | `chat-column chat-scroll-container` |
| ui.row (upload row) | `upload-row` | `upload-row` |
| ui.upload | `file-add` | — |
| ui.select (voice) | `voice-select` | — |
| ui.row (input row) | — | `chat-input-row` |
| ui.button (attachment) | `attachment-btn` | `attachment-button` |
| ui.button (STT/STS) | — | `sts-button` |
| ui.textarea | `input-box` | `chat-input-text-area` |
| ui.button (send) | `send-btn` | `pd-button send-button` |
| ui.button (stop) | `stop-btn` | `pd-button stop-button` |

---

## settings_view.py

| Component | ID | CSS Classes |
|-----------|-----|-------------|
| ui.dialog | `settings-dialog` | `pd-dialog` |
| ui.column (main) | `settings-main-column` | `settings-main-column` |
| ui.row (button row) | `settings-btn-row` | `settings-buttons-row` |
| ui.button (load config) | `load-config-btn` | `pd-button load-button` |
| ui.button (save config) | `save-config-btn` | `pd-button save-button` |
| ui.button (apply config) | `apply-config-btn` | `pd-button apply-button` |
| ui.button (close settings) | `close-settings-btn` | `pd-button close-settings-button` |
| ui.tabs | `settings-tabs` | — |
| ui.tab (API) | `api-tab` | — |
| ui.tab (Memory) | `memory-tab` | — |
| ui.tab (Skills) | `skills-tab` | — |
| ui.tab (Toolbox) | `toolbox-tab` | — |
| ui.tab (Guardrail) | `guardrail-tab` | — |
| ui.tab_panel (API) | `api-tab-panel` | — |
| ui.tab_panel (Memory) | `memory-tab-panel` | — |
| ui.tab_panel (Skills) | `skills-tab-panel` | — |
| ui.tab_panel (Toolbox) | `toolbox-tab-panel` | — |
| ui.tab_panel (Guardrail) | `guardrail-tab-panel` | — |

---

## api_settings_form.py

| Component | ID | CSS Classes |
|-----------|-----|-------------|
| ui.column | `settings-column` | `settings-column` |
| ui.input (session name) | `name-input` | `param-input` |
| ui.select (API) | `api-select` | `param-input` |
| ui.input (URL) | `url-input` | `param-input` |
| ui.select (key) | `key-select` | `param-input` |
| ui.select (model) | `model-select` | `param-input` |
| ui.textarea (system prompt) | `system-prompt-input` | `param-input` |
| ui.input (max tokens) | `max-tokens-input` | `param-input` |
| ui.input (max rounds) | `max-rounds-input` | `param-input` |
| ui.textarea (api kwargs) | `api-kwargs-input` | `param-input` |

---

## guardrail_settings_form.py

| Component | ID | CSS Classes |
|-----------|-----|-------------|
| ui.column | `guardrail-settings-column` | `settings-column` |
| ui.select (guardrail) | `guardrail-select` | `param-input` |

*(Dynamic parameter inputs have no ids set.)*

---

## memory_settings_form.py

| Component | ID | CSS Classes |
|-----------|-----|-------------|
| ui.column | `memory-settings-column` | `settings-column` |
| ui.select (memory manager) | `memory-select` | `param-input` |

*(Dynamic parameter inputs have no ids set.)*

---

## skills_settings_form.py

| Component | ID | CSS Classes |
|-----------|-----|-------------|
| ui.column | `skill-settings-column` | `settings-column` |
| ui.select (skill manager) | `skill-select` | `param-input` |

*(Dynamic parameter inputs have no ids set.)*

---

## toolbox_settings_form.py

| Component | ID | CSS Classes |
|-----------|-----|-------------|
| ui.column | `toolbox-settings-column` | `settings-column` |
| ui.select (toolbox) | `toolbox-select` | `param-input` |

*(Dynamic parameter inputs have no ids set.)*

---

## choices_dialog.py

| Component | ID | CSS Classes |
|-----------|-----|-------------|
| ui.dialog | `choices-dialog` | `pd-dialog` |
| ui.column | `choices-column` | — |
| ui.select | `choices-selector` | `param-input` |
| ui.row (button row) | `choices-btn-row` | `choices-dialog-row` |
| ui.button (delete) | `delete-btn` | `pd-button delete-button` |
| ui.button (confirm) | `confirm-btn` | `pd-button confirm-button` |
| ui.button (cancel) | `cancel-btn` | `pd-button cancel-button` |

---

## confirm_dialog.py

| Component | ID | CSS Classes |
|-----------|-----|-------------|
| ui.dialog | `confirm-dialog` | `pd-dialog` |
| ui.markdown | `confirm-msg-markdown` | `pd-markdown confirm-markdown` |
| ui.row (button row) | `confirm-btn-row` | `confirm-dialog-row` |
| ui.button (yes) | `confirm-yes-btn` | `pd-button yes-button` |
| ui.button (no) | `confirm-no-btn` | `pd-button no-button` |

---
