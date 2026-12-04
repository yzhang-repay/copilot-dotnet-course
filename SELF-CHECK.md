# Self-check answers

1. **Accept, cycle or open the panel of suggestions?**
   `Tab` accepts the ghost text. `Alt+]` and `Alt+[` cycle through alternatives, and `Esc` dismisses. `Ctrl+Enter` opens the Completions Panel (about 10 options, each with "Accept Solution").

2. **Four slash commands:**
   - `/explain` explains the selected code.
   - `/doc` adds documentation comments.
   - `/fix` proposes a fix for problems in the selection.
   - `/tests` generates unit tests (xUnit by default, and you can ask for MSTest). `/generate` is a fifth that generates code for a request.

3. **Chat vs inline chat vs Edits:**
   - The Chat panel is a conversation about the project or code, and it doesn't change files on its own.
   - Inline chat (`Ctrl+I`) works on the selected code in place.
   - Edits mode applies changes across multiple files you add to its working set, and you review and accept them.

4. **Auto-install Copilot in a Codespace:**
   List the extensions (`GitHub.copilot`, `ms-dotnettools.csdevkit`) under `customizations.vscode.extensions` in `.devcontainer/<name>/devcontainer.json`.

5. **Why review generated code, and what never goes in a prompt?**
   The output can be wrong, insecure, costly or not what you intended, and you are responsible for it. Never put secrets, credentials or sensitive data (at work: PAN, PII, proprietary code) in prompts or source.

6. **`azd` commands:**
   - `azd init` initializes a project from a template and creates local files.
   - `azd up` provisions the Azure resources and deploys the app.
   - `azd down` deletes the resources to stop charges. `azd auth login` signs you in to Azure first.
