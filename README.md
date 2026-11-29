# bbt

`bbt` is a .NET CLI for Bitbucket Cloud pull request workflows.

`bbt` has profile-based authentication, commands that read and write pull requests, and structured JSON output for scripts. It also has a raw API command for endpoints that do not have a dedicated command yet.

## Install

```bash
dotnet tool install --global MkDevForge.Bbt
```

Verify the installation:

```bash
bbt --version
```

Then authenticate:

```bash
bbt auth login
```

By default, `bbt auth login` prompts for an email address and an API token. For non-interactive use, pass the credentials as flags:

```bash
bbt auth login --email <atlassian-email> --token <api-token>
```

## Requirements

- A Bitbucket Cloud account
- A Bitbucket API token
- The email address of your Atlassian account. `bbt` uses HTTP Basic authentication with `email:token`.
- Optional: `jq`, for the `--jq` flag

The API token must have at least these scopes:

- `read:repository:bitbucket`
- `read:workspace:bitbucket`
- `read:user:bitbucket`
- `read:pullrequest:bitbucket`
- `write:pullrequest:bitbucket`

## Quick start

1. Authenticate from the directory of your Bitbucket Cloud repository:

```bash
bbt auth login
```

2. List the open pull requests. `bbt` reads the workspace and the repository from the Git `origin` remote:

```bash
bbt pr list
```

3. View the pull request of your current branch. You can also pass a pull request ID:

```bash
bbt pr view
```

4. Get a normalized pull request summary for scripts:

```bash
bbt pr summary --json
```

5. Get the diff as structured JSON:

```bash
bbt pr diff <id> --json
```

## Commands

### Authentication

- `bbt auth login [--email <email>] [--token <token>] [--workspace <slug>] [--profile <name>]`
- `bbt auth switch <profile>`
- `bbt auth status [--check]`
- `bbt auth logout [--profile <name>]`

`auth login` validates the credentials with Bitbucket Cloud before it saves them. If you pass `--workspace`, `auth login` also validates your access to that workspace. It then stores the workspace as the default workspace of the profile.

If you omit `--email` or `--token`, `auth login` prompts for the missing value. It does not prompt when stdin is redirected. Before `auth login` prompts for a token, it prints the minimum token scopes.

`auth status --check` validates the credentials against the live API.

### Pull requests

- `bbt pr list [--state <STATE>] [--limit <n>]`
- `bbt pr view [<id>]`
- `bbt pr summary [<id>]`
- `bbt pr diff [<id>] [--include-raw]`
- `bbt pr comments [<id>] [--limit <n>] [--sort <expr>] [--page <n>] [--pagelen <n>] [--paginate] [--contains <text> | -q/--query <expr>]`
- `bbt pr threads [<id>] [--limit <n>] [--sort <expr>] [--pagelen <n>] [--contains <text> | -q/--query <expr>]`
- `bbt pr create [-t/--title <text>] [--body <text>|--body-file <path>] [-s/--source <branch>] [-d/--destination <branch>] [-r/--reviewer <id>]... [--close-source-branch] [--draft]`
- `bbt pr comment <id> (--body <text> | --body-file <path>) [--reply-to <comment-id>] [--file <path> --line <n> [--line-end <n>] [--side <to|from>]]`
- `bbt pr review <id> (--approve|--unapprove|--request-changes|--unrequest-changes) [--body <text>|--body-file <path>]`

Notes:

- `<id>` is optional for `pr view`, `pr summary`, `pr diff`, `pr comments`, and `pr threads`. If you omit `<id>`, `bbt` uses the pull request of your current Git branch.
- `pr comment` and `pr review` always require a pull request ID.
- `pr list` defaults to `--state OPEN`.
- Inline comments default to `--side to`, which is the new side of the diff.
- `pr summary --json` prints one normalized object for metrics.
  - If the activity log of the pull request has a `MERGED` state transition, `bbt` reads `mergedAt` from that entry.
  - If Bitbucket Cloud does not show that transition, `mergedAt` is `null`. `bbt` does not use `updated_on` as a substitute.
- `pr comments` defaults to `--sort -created_on`, which puts the newest comment first.
  - By default, it returns one page of 50 comments.
  - To get more comments, use `--paginate`, a larger `--pagelen`, or `--limit`.
- `pr threads` groups comments into discussion threads. A thread is a root comment and all its replies, nested replies included.
  - The `--sort` flag sets the order of the threads. It defaults to `-created_on`.
  - If you use `--contains` or `-q`, the newest matching comment of each thread sets the order.
  - The defaults are `--limit 20` and `--pagelen 100`.
- `pr create`:
  - Push the source branch before you run `pr create`.
  - `--source` defaults to the current Git branch.
  - `--destination` defaults to the main branch of the repository.
  - `--title` defaults to the subject of the latest commit on the source branch. `bbt` reads the pushed `origin/<source>` tip when it is available. This default applies only when the `origin` of the checkout is the target repository.
  - `--reviewer` accepts a UUID in `{...}` format or an Atlassian account ID. You can pass `--reviewer` more than once.
- If you pass `--body` or `--body-file` to `pr review`, `bbt` posts a global comment first. Then it applies the review action.
- `bbt` retries a POST or PATCH request only after a `429` response. After a gateway error or a lost connection, `bbt` does not send the request again, because Bitbucket Cloud has possibly applied it. Check the current state before you run the command again.

#### Pull request comment threads

During code review, prefer `pr threads` to `pr comments`. It shows discussions instead of a flat list of comments.

```bash
# newest active threads for the PR of your current branch
bbt pr threads

# filter threads that mention a phrase (matches any comment in the thread)
bbt pr threads --contains "AI Code Review"

# JSON thread objects: root + replies + lastActivityOn
bbt pr threads --json

# root ids only (one per line)
bbt pr threads --quiet

# fetch more threads (may require more API calls)
bbt pr threads --limit 50
```

### Raw API access

- `bbt api <PATH> <METHOD> [--input <file>] [--paginate]`

`--paginate` follows the Bitbucket Cloud `next` links and prints one merged `values` array. `bbt` also accepts the method before the path: `bbt api <METHOD> <PATH> ...`.

`bbt` replaces these placeholders in the path:

- `{workspace}`
- `{repo}` or `{repo_slug}`

Example:

```bash
bbt api "/repositories/{workspace}/{repo}/pullrequests?state=OPEN&pagelen=10" GET --paginate --json
```

### LLM context

- `bbt llms`
- `bbt llms --json`

These commands print one complete reference of the CLI for AI and automation tools.

## Output and scripting flags

Most commands support these flags:

- `--json` prints structured output.
- `--fields <csv>` keeps only the listed top-level fields of the JSON output.
- `--jq <expr>` sends the JSON output through the external `jq` program.
- `--quiet` prints minimal output.
- `--verbose` prints request diagnostics to stderr.
- `--no-retry` disables the retry and backoff for transient errors.

Rules:

- `--fields` and `--jq` require `--json`.
- You cannot use `--json` and `--quiet` together.
- `jq` is necessary only when you use `--jq`.

## Workspace and repository resolution

When a command requires a workspace and a repository, `bbt` looks for them in this order:

1. CLI flags: `--workspace` and `--repo`
2. Environment variables: `BBT_WORKSPACE` and `BBT_REPO`
3. The defaults of the current profile
4. The Git `origin` URL: `https://bitbucket.org/<workspace>/<repo>.git` or `git@bitbucket.org:<workspace>/<repo>.git`

The workspace and the repository can come from different sources in the same command.

## Environment variables

- `BBT_EMAIL`
- `BBT_TOKEN`
- `BBT_WORKSPACE`
- `BBT_REPO`
- `BBT_BASE_URL`: the default is `https://api.bitbucket.org/2.0`.
- `BBT_ALLOW_INSECURE_HTTP`: set this variable to let `bbt` send credentials over `http://` URLs. This is not recommended.
- `BBT_DISABLE_CRL_CHECK`: set this variable to disable the TLS certificate revocation check.

Environment variables override profile values.

## Credential and configuration storage

- `bbt` stores non-secret configuration in `config.json`, in the application configuration directory of the operating system.
- `bbt` stores API tokens in these locations:
  - macOS: Keychain
  - Windows: Credential Manager
  - Linux: `secret-tool`, when it is available
  - Linux fallback: a token file with `0600` permissions

## Current scope

- `bbt` supports Bitbucket Cloud only.
- `bbt` supports API token authentication only. It does not have an OAuth flow yet.
- `bbt` does not have a dedicated `pr comment edit` command yet. Use `bbt api PUT .../comments/{id}` instead.

## License

MIT. See [LICENSE](LICENSE).
