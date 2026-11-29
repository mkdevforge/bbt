# Bitbucket Cloud API contracts (bbt v0.1)

This document records the API contracts that `bbt` v0.1 uses. It covers only the endpoints and fields that the v0.1 commands use.

Last reviewed: 2026-04-17

## 1) Base contract

### Base URL

`bbt` sends all requests to this base URL:

```
https://api.bitbucket.org/2.0
```

### Authentication (API token)

`bbt` uses HTTP Basic authentication. The username is the email address of the Atlassian account. The password is a Bitbucket API token.

```
Authorization: Basic base64("<email>:<api_token>")
```

`bbt` does not print tokens and does not log the `Authorization` header.

### Headers that `bbt` sends

- `Accept: application/json`. This is the default. `bbt` overrides it when it downloads a diff.
- `User-Agent: bbt/<version>`

### Error response shape

A Bitbucket Cloud error response is usually a JSON object with this shape:

```json
{
  "type": "error",
  "error": {
    "message": "Human readable message",
    "detail": "More detail (optional)",
    "fields": { }
  }
}
```

For an error response, `bbt` shows:
- the HTTP status code and reason
- `error.message` and `error.detail`, when they are present
- the raw response text, when the body is not valid JSON

## 2) Pagination, filtering, and sorting

### Paging envelope

Most list endpoints return an object with this shape:

```json
{
  "pagelen": 30,
  "page": 1,
  "size": 123,
  "next": "https://api.bitbucket.org/2.0/…?page=2",
  "values": [ ... ]
}
```

The command sets how far `bbt` follows `next`:
- `pr list`, the pull request lookup by branch, and the activity log: `bbt` follows `next` until a response has no `next`. `pr list` stops earlier if it reaches `--limit`.
- `pr comments`: `bbt` gets one page. It follows `next` only when you pass `--paginate`, or when `--limit` is larger than the page length. With `--page` and without `--paginate`, `bbt` gets only that page.
- `pr threads`: `bbt` follows `next` until it has `--limit` threads, or until a response has no `next`.
- `bbt api`: `bbt` follows `next` only when you pass `--paginate`.

### Query parameters that `bbt` uses

- `pagelen`: integer. `bbt` sends it on the first request of each list.
- `page`: optional integer, for the comment list.
- `state`: string, for the pull request list. `bbt` sends one value. The values are `OPEN|MERGED|DECLINED|SUPERSEDED`.
- `sort`: optional string, for the comment list.
- `q`: optional string, for the comment list.

The endpoint sections below give the default values.

Note: `bbt` does not use `q` to find a pull request by branch. It lists the open pull requests and filters them in the client.

## 3) Endpoint contracts (v0.1)

In all paths below:
- `{workspace}` is the workspace slug.
- `{repo_slug}` is the repository slug.
- `{pull_request_id}` is the integer ID of the pull request.

### 3.1 Authentication validation

#### `GET /user`

Commands that use this endpoint:
- `bbt auth login`, to validate the credentials
- `bbt auth status --check`

Request:

```
GET https://api.bitbucket.org/2.0/user
Accept: application/json
Authorization: Basic …
```

Responses:
- `200 application/json`: current user object
- `401 application/json`: invalid or missing credentials

Fields that `bbt` uses:
- `display_name`: string
- `nickname`: string
- `uuid`: string

#### `GET /workspaces/{workspace}`

Commands that use this endpoint:
- `bbt auth login --workspace <slug>`, to validate the workspace slug and the access to the workspace

Responses:
- `200 application/json`: workspace object
- `401 application/json`: invalid or missing credentials
- `404 application/json`: workspace not found, or no access

Fields that `bbt` uses:
- `slug`: string
- `name`: string

### 3.2 Pull requests

#### `GET /repositories/{workspace}/{repo_slug}/pullrequests`

Commands that use this endpoint:
- `bbt pr list`
- `bbt pr view`, `bbt pr summary`, `bbt pr diff`, `bbt pr comments`, and `bbt pr threads`, when you omit `<id>`. `bbt` lists the open pull requests and filters them by `source.branch.name`.

Query parameters:
- `state`: `bbt` always sends one value. `pr list` sends the `--state` value, which defaults to `OPEN`. The lookup by branch sends `OPEN`.
- `pagelen`: `bbt` sends 50.

Responses:
- `200 application/json`: paginated pull request list
- `401`: the body can be empty
- `404 application/json`: repository not found, or no access

Fields that `bbt` uses:
- `id`: integer
- `title`: string
- `state`: string
- `author`: object with the display name, nickname, and UUID
- `source.branch.name`: string
- `destination.branch.name`: string
- `links.html.href`: string
- `created_on` and `updated_on`: ISO 8601 timestamps

#### `GET /repositories/{workspace}/{repo_slug}/pullrequests/{pull_request_id}`

Commands that use this endpoint:
- `bbt pr view <id>`
- `bbt pr summary <id>`

Responses:
- `200 application/json`: pull request object
- `401`: the body can be empty
- `404 application/json`: not found, or no access

Fields that `bbt` uses, in addition to the list fields:
- `description`: string
- `comment_count`: integer. The total number of comments on the pull request.
- `reviewers[]`: array of accounts
- `participants[]`: array. `bbt` reads the approved and changes-requested states from it.

#### `GET /repositories/{workspace}/{repo_slug}/pullrequests/{pull_request_id}/activity`

Commands that use this endpoint:
- `bbt pr summary <id>`, only when the state of the pull request is `MERGED`. `bbt` gets `mergedAt` from this endpoint.

Responses:
- `200 application/json`: paginated activity log
- `401`: the body can be empty
- `404 application/json`: not found, or no access

Fields that `bbt` uses:
- `values[].update.state`: string. An entry with `MERGED` marks the merge state transition.
- `values[].update.date`: ISO 8601 timestamp. `bbt` uses this exact timestamp for `mergedAt`.

Notes:
- `bbt` does not use `updated_on` as a substitute for the merge timestamp.
- If Bitbucket Cloud returns no activity entry with `update.state == MERGED`, `bbt` sets `mergedAt` to `null`.

#### `GET /repositories/{workspace}/{repo_slug}/pullrequests/{pull_request_id}/diff`

Commands that use this endpoint:
- `bbt pr diff`

Contract notes:
- The endpoint responds with a `302` redirect to a diff resource. The client must follow the redirect and download the diff text.
- The diff resource is usually a `text/plain` unified diff.

Responses:
- `302`: no body. The `Location: …` header gives the diff resource.

#### `GET /repositories/{workspace}/{repo_slug}/pullrequests/{pull_request_id}/comments`

Commands that use this endpoint:
- `bbt pr comments`
- `bbt pr threads`

Query parameters:
- `pagelen`: 1 to 100. `pr comments` sends 50 by default. With `--paginate` it sends 100. With `--limit` it sends the smaller of `--limit` and 100. `pr threads` sends 100 by default.
- `page`: optional. `pr comments` sends it for `--page`.
- `sort`: the default is `-created_on` for the two commands.
- `q`: optional. For `--contains <text>`, `bbt` sends `content.raw~"<text>"`. For `-q/--query`, `bbt` sends your expression.

`pr threads` makes the requests in two steps:
- If you pass `--contains`, `-q`, or a `--sort` other than the default, `bbt` first lists the matching comments with `sort` and `q`.
- `bbt` then lists the comments with `sort=-created_on` and no `q`, and groups them into threads by `parent.id`.

Responses:
- `200 application/json`: paginated comment list
- `403 application/json`: insufficient permission
- `404 application/json`: pull request not found, or no access

Fields that `bbt` uses:
- `id`: integer
- `content.raw`: string
- `inline`: object. The `POST` endpoint below shows its fields.
- `user`: account
- `parent.id`: integer. Only a reply has this field.
- `created_on` and `updated_on`: ISO 8601 timestamps
- `deleted`: boolean
- `links.html.href`: string

#### `POST /repositories/{workspace}/{repo_slug}/pullrequests/{pull_request_id}/comments`

Commands that use this endpoint:
- `bbt pr comment`
- `bbt pr review`, when you pass `--body` or `--body-file`. `bbt` posts a global comment first.

Request body:

```json
{
  "content": { "raw": "text" },
  "parent": { "id": 123 },
  "inline": {
    "path": "src/Foo.cs",
    "to": 42,
    "start_to": 40
  }
}
```

Rules:
- `content.raw` is mandatory. `bbt` sends no other field in `content`.
- `parent.id` is optional. For `--reply-to`, `bbt` sends the ID of the comment that you reply to.
- The inline anchor is optional.
- The example shows all fields. `bbt` sends `parent` or `inline`, not the two together.
- An inline anchor must have `inline.path`.
- New side, which is the default: set `to` for one line, or `start_to` and `to` for a range.
- Old side, for deleted lines: set `from` for one line, or `start_from` and `from` for a range.

Responses:
- `201 application/json`: created comment object
- `403 application/json`: insufficient permission
- `404 application/json`: pull request not found, or no access

#### `POST /repositories/{workspace}/{repo_slug}/pullrequests`

Commands that use this endpoint:
- `bbt pr create`

Request body:

```json
{
  "title": "Add feature",
  "description": "markdown text",
  "source": { "branch": { "name": "feature/x" } },
  "destination": { "branch": { "name": "main" } },
  "reviewers": [{ "uuid": "{...}" }, { "account_id": "557058:..." }],
  "close_source_branch": true,
  "draft": true
}
```

Rules:
- `title` and `source.branch.name` are mandatory.
- If you do not pass `--destination`, `bbt` omits `destination`. Bitbucket Cloud then uses the main branch of the repository.
- `bbt` omits `description`, `reviewers`, `close_source_branch`, and `draft` unless you set them.
- If a reviewer value is in braces, `bbt` sends it as `uuid`. `bbt` sends all other values as `account_id`.

Responses:
- `201 application/json`: created pull request object
- `400 application/json`: invalid request. For example, the source branch does not exist or a reviewer is invalid.
- `403 application/json`: insufficient permission
- `404 application/json`: repository not found, or no access

### 3.3 Review actions

#### `POST /repositories/{workspace}/{repo_slug}/pullrequests/{pull_request_id}/approve`

Commands that use this endpoint:
- `bbt pr review --approve`

Responses:
- `200 application/json`: participant object
- `401 application/json`: invalid or missing credentials
- `404 application/json`: not found, or no access

#### `DELETE /repositories/{workspace}/{repo_slug}/pullrequests/{pull_request_id}/approve`

Commands that use this endpoint:
- `bbt pr review --unapprove`

Responses:
- `204`: no body
- `400 application/json`: invalid state. For example, you did not approve the pull request.
- `401 application/json`
- `404 application/json`

#### `POST /repositories/{workspace}/{repo_slug}/pullrequests/{pull_request_id}/request-changes`

Commands that use this endpoint:
- `bbt pr review --request-changes`

Responses:
- `200 application/json`: participant object
- `400 application/json`: invalid state
- `401 application/json`
- `404 application/json`

#### `DELETE /repositories/{workspace}/{repo_slug}/pullrequests/{pull_request_id}/request-changes`

Commands that use this endpoint:
- `bbt pr review --unrequest-changes`

Responses:
- `204`: no body
- `400 application/json`
- `401 application/json`
- `404 application/json`

## 4) CLI to API mapping table (v0.1)

| CLI command | HTTP calls | Notes |
| --- | --- | --- |
| `bbt auth login` | `GET /user`. With `--workspace`, also `GET /workspaces/{workspace}`. | `bbt` validates the credentials before it stores the token. |
| `bbt auth status --check` | `GET /user` | `--check` is the only mode that uses the network. |
| `bbt pr list` | `GET /repositories/{ws}/{repo}/pullrequests?state=…`, paged | The default is `state=OPEN`. |
| `bbt pr view <id>` | `GET /repositories/{ws}/{repo}/pullrequests/{id}` | If you omit `<id>`, `bbt` lists the open pull requests and filters them by branch name. |
| `bbt pr summary <id>` | `GET /repositories/{ws}/{repo}/pullrequests/{id}`, `GET /repositories/{ws}/{repo}/pullrequests/{id}/diff`, and for a merged pull request `GET /repositories/{ws}/{repo}/pullrequests/{id}/activity` | `bbt` reads `comment_count` from the pull request object. `mergedAt` comes from the latest activity entry with `update.state == MERGED`. If there is no such entry, `mergedAt` is `null`. |
| `bbt pr diff <id>` | `GET /repositories/{ws}/{repo}/pullrequests/{id}/diff`, then the target of the `302` redirect | Human mode prints the raw diff. JSON mode parses the diff. |
| `bbt pr comments <id>` | `GET /repositories/{ws}/{repo}/pullrequests/{id}/comments` | If you omit `<id>`, `bbt` first finds the pull request by branch. `bbt` gets one page unless you pass `--paginate` or a larger `--limit`. |
| `bbt pr threads <id>` | `GET /repositories/{ws}/{repo}/pullrequests/{id}/comments`, paged | `bbt` reads the comments from newest to oldest and groups them by root comment. With a filter or a custom `--sort`, `bbt` first lists the matching comments. |
| `bbt pr create` | `POST /repositories/{ws}/{repo}/pullrequests` | The source defaults to the current branch. The title defaults to the subject of the latest commit. |
| `bbt pr comment <id>` | `POST /repositories/{ws}/{repo}/pullrequests/{id}/comments` | An inline anchor uses the `inline.*` fields. `--reply-to` uses `parent.id`. |
| `bbt pr review …` | Optional `POST …/comments`, then `POST` or `DELETE` on `approve` or `request-changes` | `bbt` posts the body as a global comment. |
| `bbt api …` | Any method and path | With `--paginate`, `bbt` merges the `values` of all `next` pages. |

## 5) Contract verification checklist (manual)

The commands below read their values from environment variables. You can copy and paste the commands, and no secret goes into a commit.

```bash
export BBT_EMAIL='user@example.com'
export BBT_TOKEN='bitbucket_api_token'
export BBT_WORKSPACE='my-workspace'
export BBT_REPO='my-repo'
```

### Validate the authentication

```bash
curl -u "$BBT_EMAIL:$BBT_TOKEN" \
  -H 'Accept: application/json' \
  'https://api.bitbucket.org/2.0/user'
```

### Validate the workspace

```bash
curl -u "$BBT_EMAIL:$BBT_TOKEN" \
  -H 'Accept: application/json' \
  "https://api.bitbucket.org/2.0/workspaces/$BBT_WORKSPACE"
```

### List the open pull requests

```bash
curl -u "$BBT_EMAIL:$BBT_TOKEN" \
  -H 'Accept: application/json' \
  "https://api.bitbucket.org/2.0/repositories/$BBT_WORKSPACE/$BBT_REPO/pullrequests?state=OPEN&pagelen=50"
```

### Get the diff and follow the redirect

```bash
curl -u "$BBT_EMAIL:$BBT_TOKEN" -v \
  "https://api.bitbucket.org/2.0/repositories/$BBT_WORKSPACE/$BBT_REPO/pullrequests/<PR_ID>/diff"
```

### Post a global pull request comment

```bash
curl -u "$BBT_EMAIL:$BBT_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"content":{"raw":"hello from curl"}}' \
  "https://api.bitbucket.org/2.0/repositories/$BBT_WORKSPACE/$BBT_REPO/pullrequests/<PR_ID>/comments"
```

### Post an inline pull request comment

```bash
curl -u "$BBT_EMAIL:$BBT_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"content":{"raw":"inline comment"},"inline":{"path":"src/Foo.cs","to":42}}' \
  "https://api.bitbucket.org/2.0/repositories/$BBT_WORKSPACE/$BBT_REPO/pullrequests/<PR_ID>/comments"
```
