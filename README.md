# Sample Stacks Repo

This folder shows the expected layout for a stacks repository consumed by the DevSpaces extension.

```
$root/
  stacks/
    example-stack.json
  templates/

```

Add more stack JSON files under `stacks/` (or your configured path). The sample demonstrates using a nested `folder` for a repo and configuring an additional `remotes` entry.

### Stack Defs

A Stack Def is a `json` file in your Stacks repo that describes an IDE setup, primarily a set of git repos for a Workspace.
Each corresponds to one Stack and will be displayed in the Stack Picker when creating a new Workspace. A Stack Def can include:

- an optional `type`, `ide`, `platforms`, and `steward` to help identify it
- an optional `folders` array to pre-create directories in the Workspace root
- _N_ repos, each with a `name` and `url` field which can
  - specify a `branch` to clone (falls back to the repo's default branch)
  - define additional remotes via `remotes` array
  - specify a `folder` to control where it's cloned relative to Workspace root
  - run `setupTask` (matching a VS Code task label in `.vscode/tasks.json`) or `setupCommand` (string or array), to auto-run post-clone
  - control setup prompting with `setupMode: "prompt" | "auto" | "none"`
  - declare `extensions` and control install prompting via `extensionsMode: "prompt" | "auto" | "none"` (host repo's `.vscode/extensions.json` also honored if present)
