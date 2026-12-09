# Project Setup & Documentation Process

This guide provides a step-by-step process for setting up a new project using our standardized documentation and environment patterns.

## Quick Start Checklist

For every new project, follow these steps to ensure consistency.

### 1. Environment Setup (Recommended First Step)

We use a **direnv -> devenv** pattern for environment management. This provides a consistent, reproducible development environment while keeping secrets secure and local.

> [!WARNING]
> Avoid devenv's `dotenv.enable = true` option. It only supports basic `key=value` pairs and will cause frustration. Use `.envrc.local` for full bash support, including variable expansion (`${VAR}`) and command execution (`$(cmd)`).

> [!NOTE]
> `.env` files are not part of this pattern. The committed `.envrc` loads `.envrc.local`, never `.env`, so copying a `.env.example` → `.env` activates nothing here. If a framework reads `.env` natively (Next.js, Vite, docker-compose), that is independent of this setup.

**A. Copy Environment Files**

Copy the environment files from the knowledge base into your new project's root.

```bash
# Replace <path-to-kb> with the actual path to your kb checkout
cp <path-to-kb>/templates/.envrc .envrc
cp <path-to-kb>/templates/.envrc.local.example .envrc.local.example
```

`.envrc` is committed directly — it contains only direnv/devenv boilerplate, no secrets. Secrets go in `.envrc.local` (gitignored).

**B. Configure `.gitignore`**

Ensure secret files are never committed. Add them to your project's `.gitignore`.

```bash
echo "" >> .gitignore
echo "# Local secrets and overrides" >> .gitignore
echo ".envrc.local" >> .gitignore
```

> **Note:** Do NOT gitignore `.envrc` — it is committed. Only `.envrc.local` (which holds secrets) is gitignored.

**C. Allow Direnv**

On first clone (or after `.envrc` changes), `direnv` will prompt for permission.

```bash
direnv allow
```

**D. Set Up Local Secrets**

Each developer creates their own `.envrc.local` from the example:

```bash
cp .envrc.local.example .envrc.local
# Edit .envrc.local with your secrets (1Password refs, API keys, etc.)
```

**E. Customize for Your Project**

- **Shared Variables:** Edit `devenv.nix` to include non-sensitive, team-wide environment variables.
- **Local Secrets:** Edit `.envrc.local.example` to document the required secrets and local overrides for your project. Developers will use this to populate their own `.envrc.local`.

**F. Secrets: SecretSpec with a 1Password Service Account (Default)**

This is the default way to give a project its secrets, for people and agents alike. Declare secrets with [SecretSpec](https://secretspec.dev/), and resolve them through a 1Password service account. Don't use the 1Password desktop app integration.

`$(op read …)` in `.envrc.local` works when a person is at the Mac. It doesn't work for agents in remote sessions, phone-driven sessions or terminal multiplexer panes. The 1Password desktop app integration and `op signin` both need Touch ID or a password at the machine. Without one, `op` reports that you are not signed in, even when the integration is turned on. A phone or another agent can't approve that prompt.

A service account needs no person to sign in. It authenticates with its token alone, "without a person signing in" ([1Password: service accounts](https://www.1password.dev/service-accounts/get-started.md)). Set one up per project, scoped to one vault:

1. **Dedicated vault.** Create a vault per project (e.g. `<project>-agents`) that holds only the keys the agent needs. Move each key there, don't copy it. With one copy, rotating a key is one edit.
2. **Service account with read access to that vault only.** Vault access can't be changed after creation; you create a new service account instead ([1Password docs](https://www.1password.dev/service-accounts/get-started)). Built-in Personal, Private and Employee vaults can't be granted at all.
3. **Token in the macOS keychain.** Copy the token to the clipboard, then pass it as an argument:

   ```bash
   security add-generic-password -U -a "$USER" -s <project>-op-service-account -w "$(pbpaste)"
   ```

   > [!WARNING]
   > **Don't paste the token at the hidden prompt** you get from `-w` with no value. In practice that prompt has cut service account tokens off at 128 characters, and tokens are longer than that. Always check the stored length against the clipboard. The keychain value may be one character longer because of the trailing newline. A stored length of exactly 128 means it was cut off.
   >
   > ```bash
   > pbpaste | wc -c
   > security find-generic-password -s <project>-op-service-account -w | wc -c
   > pbcopy < /dev/null   # clear the clipboard afterwards
   > ```
   >
   > Passing the token as an argument has a cost: any process running as the same user can see it in `ps` while the command runs ([example](https://github.com/NousResearch/hermes-agent/pull/123192)). That brief exposure is accepted in exchange for avoiding the truncation.

4. **Declare the secret with [SecretSpec](https://github.com/cachix/secretspec/blob/main/docs/src/content/docs/providers/onepassword.mdx).** `onepassword+token://<vault>` selects service account authentication. `ref` names an existing item and field:

   ```toml
   # secretspec.toml
   [profiles.default]
   SOME_API_KEY = { description = "API key for <tool>", required = true, ref = { item = "<item title>", field = "credential" }, providers = ["onepassword+token://<project>-agents"] }
   ```

5. **Hand the token to SecretSpec only, at launch.** A devenv script reads the token from the keychain, sets `OP_SERVICE_ACCOUNT_TOKEN` for `secretspec run` alone, and starts the tool with the token removed:

   ```nix
   # devenv.nix
   scripts.<tool>-agent = {
     description = "<tool> with secrets from SecretSpec";
     exec = ''
       if ! token="$(security find-generic-password -s <project>-op-service-account -w 2>/dev/null)" || [ -z "$token" ]; then
         echo "<tool>-agent: no 1Password service account token for <project>." >&2
         echo "  Create a service account with read access to the <project>-agents vault," >&2
         echo "  then store its token: see PROJECT_SETUP_GUIDE.md section 1F, step 3." >&2
         exit 1
       fi
       OP_SERVICE_ACCOUNT_TOKEN="$token" exec secretspec run --reason "<tool>-agent launch" -- \
         env -u OP_SERVICE_ACCOUNT_TOKEN \
         <tool> "$@"
     '';
   };
   ```

   SecretSpec 0.15 and later can also read the token itself through a provider credential (`credentials = { service_account_token = "keyring" }`), with no environment variable involved ([SecretSpec docs](https://github.com/cachix/secretspec/blob/main/docs/src/content/docs/providers/onepassword.mdx)).

**Fail loudly when the service account is missing; never fall back to a prompt.** A project without a service account should stop with an error that says what to set up, not hang on Touch ID. Two rules make that happen:

- **Name the service account in the provider.** Use `onepassword+token://<vault>`, never `onepassword://<vault>`, in `secretspec.toml` and in the user config. The `+token` scheme "selects service account authentication" ([SecretSpec: 1Password provider](https://secretspec.dev/providers/onepassword/)). The same page lists desktop app integration among the provider's authentication methods, and that is the method that prompts. SecretSpec's docs don't say what `+token` does when no token is set, so don't rely on it to fail. The keychain check in the script above is what guarantees the loud failure.
- **Check before you need it.** Add a script that runs `secretspec check` without prompting, so a missing token or secret shows up at setup time rather than mid-task. With `--no-prompt`, `check` exits with an error if anything is missing, instead of asking ([SecretSpec CLI reference](https://secretspec.dev/reference/cli/)):

  ```nix
  # devenv.nix
  scripts.secrets-check = {
    description = "Fail if this project's secrets can't be resolved without a prompt";
    exec = ''
      if ! token="$(security find-generic-password -s <project>-op-service-account -w 2>/dev/null)" || [ -z "$token" ]; then
        echo "secrets-check: no 1Password service account token for <project>." >&2
        echo "  Set one up: see PROJECT_SETUP_GUIDE.md section 1F." >&2
        exit 1
      fi
      OP_SERVICE_ACCOUNT_TOKEN="$token" exec secretspec check --no-prompt --reason "secrets-check"
    '';
  };
  ```

  List `secrets-check` in the project README's setup verification steps (section 3).

**Never export `OP_SERVICE_ACCOUNT_TOKEN` in `.envrc` or `.envrc.local`.** Every process in the devenv shell would inherit it, AI agents included.

**What this protects, and what it doesn't.** Removing the token from the tool's environment keeps it out of logs, child processes and anything that dumps the environment. It doesn't stop a determined agent: the agent runs as the same user, so it can read the keychain item itself. The real limit is scope. The token can read one vault, and that vault holds only what the agent is already meant to use.

**Test with `op run`, not `$(op read …)`.** When `op` fails, `X=$(op read …) cmd` still runs `cmd` with an empty `X`, which can look like success. `op run --env-file <file> -- cmd` has been seen to fail closed: when a reference couldn't be resolved, `cmd` didn't run. That comes from use, not from the 1Password docs, so make it fail once deliberately (e.g. with a misspelt item name) before you rely on it. The same applies to `$(op read …)` in `.envrc.local`: a failed read exports an empty value and direnv carries on.

**G. SecretSpec Commands to Know**

SecretSpec ships with devenv ([devenv: SecretSpec integration](https://devenv.sh/integrations/secretspec/)). Run these inside the devenv shell. Agents should always pass `--reason`: the project setting `require_reason` "Defaults to `"agents"`", which means a reason is required when SecretSpec detects that an AI agent is calling it. That detection is heuristic, so don't count on it ([SecretSpec configuration reference](https://secretspec.dev/reference/configuration/)).

| Command | Use it for | Notes |
|---|---|---|
| `secretspec check --no-prompt --reason "<why>"` | Confirming every declared secret resolves | Exits with an error if one is missing, instead of prompting ([CLI reference](https://secretspec.dev/reference/cli/)). Wrap it as in `secrets-check` above. |
| `secretspec run --reason "<why>" -- <cmd>` | Giving secrets to one command | Injects them as environment variables of `<cmd>` only ([CLI reference](https://secretspec.dev/reference/cli/)). Prefer this to setting `env.X = config.secretspec.secrets.X` in `devenv.nix`, which puts the value in the whole shell. devenv's own docs recommend loading secrets at runtime and exposing them "only to the processes that need them" ([devenv: SecretSpec integration](https://devenv.sh/integrations/secretspec/)). |
| `secretspec config show` | Seeing the effective config for this project | Read-only ([CLI reference](https://secretspec.dev/reference/cli/)). `secretspec config global show` shows the user-wide config. |
| `secretspec config global init` | Setting machine-wide defaults | Interactive. It writes `~/.config/secretspec/config.toml`, which applies to every project ([CLI reference](https://secretspec.dev/reference/cli/)). Don't set a default profile that projects don't define. In our use, a default profile of `development` broke every project whose `secretspec.toml` only has `default`. |
| `secretspec set KEY` | Storing a new value | With the 1Password provider it creates a Secure Note named `secretspec/{project}/{profile}/{key}` ([1Password provider](https://secretspec.dev/providers/onepassword/)). For a key that already lives in 1Password, use `ref = { item = "…", field = "…" }` instead, so there's one copy and rotating it is one edit. A `ref` never creates items. |

**Profiles** are sets of secrets per environment; other profiles inherit from `default` unless they opt out (SecretSpec 0.19+) ([configuration reference](https://secretspec.dev/reference/configuration/)). Most projects need only `default`.

**H. Worked Example: an AI CLI with Its Own API Key**

The pattern: wrap the tool in a devenv script that checks for the service account token, then starts the tool through `secretspec run`, so the key reaches that tool and nothing else. Here it's the agy (Antigravity) CLI with a Gemini API key. The agy behaviour below comes from our own use, not from agy's docs. Check it against your version.

1. **Declare the key** in `secretspec.toml`:

   ```toml
   [profiles.default]
   GEMINI_API_KEY = { description = "Gemini API key for agy", required = true, ref = { item = "<item title>", field = "credential" }, providers = ["onepassword+token://<project>-agents"] }
   ```

2. **Wrap the tool** in `devenv.nix`:

   ```nix
   scripts.agy-gemini = {
     description = "agy with a Gemini API key from SecretSpec";
     exec = ''
       if ! token="$(security find-generic-password -s <project>-op-service-account -w 2>/dev/null)" || [ -z "$token" ]; then
         echo "agy-gemini: no 1Password service account token for <project>." >&2
         echo "  Set one up: see PROJECT_SETUP_GUIDE.md section 1F." >&2
         exit 1
       fi
       OP_SERVICE_ACCOUNT_TOKEN="$token" exec secretspec run --reason "agy-gemini launch" -- \
         env -u OP_SERVICE_ACCOUNT_TOKEN \
         agy --settings '{"modelProvider":"gemini"}' --model <model> "$@"
     '';
   };
   ```

3. **Know the tool's quirks** (observed in use):
   - agy reads only `GEMINI_API_KEY`. It ignored `GOOGLE_API_KEY` and `.env` files.
   - agy ignored `GEMINI_API_KEY` unless `modelProvider` was `gemini`. Passing `--settings` per run, as above, leaves the global Google sign-in alone.
   - On a Google Workspace account, the sign-in alone didn't give access to the paid models, so the API key is what unlocks them.

4. **Verify it end to end:** `agy-gemini -p "reply with the single word ok"`.

5. **If it fails, check the key before blaming the wrapper.** List the models the key can see: `GET https://generativelanguage.googleapis.com/v1beta/models` with the key in an `x-goog-api-key` header. If your model isn't listed, the problem is the key or its project, not SecretSpec.

To reuse the pattern for another tool, change three things: the secret's name, the script name, and the tool's command line.

### 2. Git Configuration

Ensure every contributor's commits are properly attributed and signed. For each new repository, configure your local Git settings using `git config edit --local`.

- **User Email:** Set your work email address via the `user.email` property.
- **Commit Signing:** We recommend using 1Password to manage SSH keys for signing commits. For the complete setup, follow the official [1Password guide on Git commit signing](https://developer.1password.com/docs/ssh/git-commit-signing/).

### 3. Setup Verification

Include setup verification instructions in your project's `README.md` to ensure developers properly configure their environment. Key verification points:

1.  **Git configuration** - Verify commits are properly signed and attributed.
2.  **Development environment** - Verify `devenv` and `direnv` are active and tools are available.
3.  **Quality tools** - Verify linting, testing, and build commands work.

See the [README template](./templates/README.md#setup-verification) for complete setup verification examples that you can customize for your project.

### 4. GitHub Repository Settings

Configure these settings immediately after creating the repo. The defaults are footguns.

**A. Squash-merge commit message format**

Go to **Settings > Pull Requests > "Allow squash merging"** and change the dropdown from the default to **"Pull request title and description"** (or **"Pull request title and commit details"**).

The factory default uses the commit message for single-commit PRs but the PR title for multi-commit PRs. This inconsistency silently breaks commit-message conventions (e.g., `KB-28: Title (#42)` becomes `fix: whatever [ai:claude] (#42)` when a PR has exactly one commit). There are [multiple GitHub Community threads](https://github.com/orgs/community/discussions/6102) complaining about this — GitHub shipped the setting as a fix but left the broken default in place.

**B. Branch protection (recommended)**

For `main` / the default branch:
- Require pull request reviews before merging
- Require status checks to pass (once CI is configured)
- Do not allow bypassing the above settings

### 5. Pre-commit Hooks Setup (Optional but Recommended)

Set up automated code quality checks that run before commits:

**A. Copy Pre-commit Configuration**

```bash
cp <path-to-kb>/.pre-commit-config.yaml .pre-commit-config.yaml
```

**B. Install Pre-commit Hooks**

```bash
pre-commit install  # Sets up git hooks
```

**C. Pre-commit Strategy Recommendations**

Use a **hybrid approach** balancing accessibility and reliability:

**Auto-installing hooks** (recommended for most tools):

- Python-based tools (YAML validation, file formatters)
- Tools with reliable cross-platform packages
- Hooks that don't require complex build processes

```yaml
- repo: https://github.com/pre-commit/pre-commit-hooks
  rev: v4.4.0
  hooks:
    - id: trailing-whitespace
    - id: end-of-file-fixer
```

**Local hooks** (use when auto-install is problematic):

- Tools that have version lag in pre-commit mirrors
- Tools with complex build requirements (like Haskell/Cabal dependencies)
- Tools you want to version-control precisely via devenv

```yaml
- repo: local
  hooks:
    - id: your-tool
      name: your-tool
      entry: your-tool
      language: system # Uses PATH, requires manual install
      files: \.ext$
```

**D. devenv Integration**

If using devenv, include pre-commit dependencies in your `devenv.nix`:

```nix
{
  packages = with pkgs; [
    pre-commit
    python3           # Required by pre-commit for Python-based hooks
    your-local-tools  # Tools for local hooks (nixfmt, prettier, etc.)
  ];
}
```

**E. Documentation Requirements**

Make hook requirements clear in your README:

- List which tools require manual installation
- Provide install commands for both devenv and manual approaches
- Warn about "command not found" errors for local hooks

**Common Patterns:**

- **nixfmt**: Use local hook (remote requires cabal/ghc, often fails)
- **prettier**: Use local hook (mirrors lag behind official releases)
- **eslint**: Use local hook (project-specific config dependencies)
- **Python tools**: Use auto-installing hooks (reliable, fast to install)

### 6. Initial Documentation Setup

Copy the core documentation templates into your project.

```bash
# Create a docs directory
mkdir -p docs

# Copy templates
cp <path-to-kb>/templates/CHANGELOG.md ./
cp <path-to-kb>/templates/CONTRIBUTING.md ./
cp <path-to-kb>/templates/AGENTS.md ./
ln -s AGENTS.md CLAUDE.md       # Claude Code reads CLAUDE.md
ln -s AGENTS.md GEMINI.md       # Gemini reads GEMINI.md
cp <path-to-kb>/templates/GUIDELINES.md ./docs/
cp <path-to-kb>/templates/TODO.md ./docs/
cp -r <path-to-kb>/templates/decisions ./docs/
```

> **Note:** `CHANGELOG.md`, `CONTRIBUTING.md`, and `AGENTS.md` live at the repo root (GitHub convention / agent discovery), not in `docs/`.
> `CLAUDE.md` and `GEMINI.md` are symlinks to `AGENTS.md` — edit `AGENTS.md` and the others follow.

Refer to the main [Engineering Handbook (README.md)](./README.md) for the philosophy on when and how to use each of these documents.

### 7. Design Guide Setup (Optional)

If the project has a visual design component (UI, components, Figma integration), set up a `DESIGN.md` file. This follows the [DESIGN.md open spec](https://github.com/google-labs-code/design.md/blob/main/docs/spec.md).

**Option A: Seed from an existing Figma file**

If the project already has a Figma file with defined styles and variables, use the [Figma-to-DESIGN.md plugin](https://github.com/bergside/design-md-figma) to generate a starter file:

1. Install the plugin in Figma
2. Run it on your project file — it extracts local styles into DESIGN.md format
3. Compare the generated file against the [KB template](./templates/DESIGN.md) — the Figma plugin typically covers colors, typography, and spacing tokens but may omit prose sections (Brand & Style rationale, Do's and Don'ts, component guidance). Fill in any missing sections from the template.
4. Review and customize the generated file

**Option B: Start from the KB template**

```bash
cp <path-to-kb>/templates/DESIGN.md ./DESIGN.md
```

Then fill in the project-specific sections (marked with `<!-- PROJECT-SPECIFIC -->` comments):

- `## Brand & Style` — brand personality, target audience, ICP framing
- `## Colors` — semantic color palette (update YAML frontmatter tokens too)
- `## Typography` — type scale (update YAML frontmatter tokens too)
- `## Components` — project-specific component token mappings
- `## Do's and Don'ts` — project-specific guardrails

**Validation**

Use the [npm CLI](https://github.com/google-labs-code/design.md) to validate your file against the spec:

```bash
npx @google/design.md lint DESIGN.md
```

This checks YAML schema, WCAG contrast ratios, circular token references, and section ordering.

## Template Customization Guide

### 1. GUIDELINES.md Customization

**For React Projects:**

```bash
# Keep: React/TypeScript sections
# Remove: Vue/Angular specific content
# Add: Your specific React patterns (hooks, context usage)
```

**For Node.js Backend:**

```bash
# Keep: Error handling, logging, security sections
# Remove: Frontend-specific content
# Add: API design patterns, database patterns
```

### 2. TODO.md Initial Setup

Replace template tasks with your project needs:

```markdown
## Now (Active Work)

- [ ] Initialize project structure
- [ ] Set up CI/CD pipeline
- [ ] Configure development environment
- [ ] Implement basic authentication
- [ ] Create initial database schema

## Next (Up Coming)

- [ ] Set up error monitoring (like Sentry)
- [ ] IaC
- [ ] Configure logging infrastructure
- [ ] Set up health check endpoints
- [ ] Implement security headers
- [ ] Configure backup strategy
```

### First Decision Record

Copy the template and create your first decision record in `docs/decisions/`:

```bash
cp docs/decisions/0000-decision-template.md docs/decisions/0001-framework-selection.md
```

Edit the frontmatter and fill in the sections (Context, Exploration, Decision, Consequences, Confirmation). See [templates/decisions/README.md](./templates/decisions/README.md) for the full format reference and status vocabulary.

## Maintenance & Integration

For guidelines on maintaining documentation, integrating with Git, and CI/CD checks, please refer to the main [Engineering Handbook (README.md)](./README.md).

## Related Resources

- [Engineering Handbook (README.md)](./README.md)
- [Template Directory](./templates/) - All template files
