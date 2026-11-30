---
name: linkedin
description: General-purpose LinkedIn automation – fetch profiles, search people and companies, send messages, manage connections, create posts, and more. Use when the user wants to interact with LinkedIn.
---

# LinkedIn Skill

You have access to `linkedin` – a CLI tool for LinkedIn automation. Use it to fetch profiles, search people and companies, send messages, manage connections, create posts, react, comment, and more.

Each command sends a request to Linked API, which runs a real cloud browser to perform the action on LinkedIn. Operations are **not instant** – expect 30 seconds to several minutes depending on complexity.

If `linkedin` is not available, install it:

```bash
npm install -g @linkedapi/linkedin-cli
```

## Authentication

If a command fails with exit code 2 (authentication error), ask the user to set up their account:

1. Go to [app.linkedapi.io](https://app.linkedapi.io) and sign up or log in
2. Connect their LinkedIn account
3. Copy the **Linked API Token** and **Identification Token** from the dashboard

Once the user provides the tokens, run:

```bash
linkedin setup --linked-api-token=TOKEN --identification-token=TOKEN
```

## Global Flags

Always use `--json` and `-q` for machine-readable output:

```bash
LINKEDAPI_CLIENT=skill:linkedin linkedin <command> --json -q
```

When using this skill, run every `linkedin ...` example below with the
`LINKEDAPI_CLIENT=skill:linkedin` prefix so Linked API can attribute usage to the skill.

| Flag | Description |
|------|-------------|
| `--json` | Structured JSON output |
| `--quiet` / `-q` | Suppress stderr progress messages |
| `--fields name,url,...` | Select specific fields in output |
| `--no-color` | Disable colors |
| `--account "Name"` | Use a specific account for this command |

## List Flags

Flags described below as comma-separated split their value on every comma. When any value contains a comma itself – a location such as `Chicago, Illinois`, an industry such as `Technology, Information and Internet`, a company such as `Example Co., Ltd.` – pass the whole list as a JSON array instead, or the value is silently split into separate filters. The JSON form needs linkedin-cli 1.2.24 or newer (`linkedin --version`; update with `npm install -g @linkedapi/linkedin-cli`):

```bash
linkedin person search --term "designer" --locations '["Chicago, Illinois","London, United Kingdom"]' --json -q
```

## Output Format

Success:
```json
{"success": true, "data": {"name": "John Doe", "headline": "Engineer"}}
```

Error:
```json
{"success": false, "error": {"type": "personNotFound", "message": "Person not found"}}
```

Exit code 0 means the API call succeeded – always check the `success` field for the action outcome. Non-zero exit codes indicate infrastructure errors:

| Exit Code | Meaning |
|-----------|---------|
| 0 | Success (check `success` field – action may have returned an error like "person not found") |
| 1 | General/unexpected error |
| 2 | Missing or invalid tokens |
| 3 | Subscription/plan required |
| 4 | LinkedIn account issue |
| 5 | Invalid arguments |
| 6 | Rate limited |
| 7 | Network error |
| 8 | Workflow timeout (workflowId returned for recovery) |

## Commands

### Fetch a Person Profile

```bash
linkedin person fetch <url> [flags] --json -q
```

Optional flags to include additional data:
- `--experience` – work history
- `--education` – education history
- `--skills` – skills list
- `--languages` – languages
- `--contact-info` – contact info: `email`, `phones`, `websites`, `birthday` (`{ month, day }`) and `connectedAt`. LinkedIn shows the email, phones, birthday and connection date only to 1st-degree connections; a missing value is `null` or `[]`, not an error
- `--posts` – recent posts (with `--posts-limit N`, `--posts-since TIMESTAMP`)
- `--comments` – recent comments (with `--comments-limit N`, `--comments-since TIMESTAMP`)
- `--reactions` – recent reactions (with `--reactions-limit N`, `--reactions-since TIMESTAMP`)

Only request additional data when needed – each flag increases execution time.

```bash
# Basic profile
linkedin person fetch https://www.linkedin.com/in/username --json -q

# With experience and education
linkedin person fetch https://www.linkedin.com/in/username --experience --education --json -q

# With last 5 posts
linkedin person fetch https://www.linkedin.com/in/username --posts --posts-limit 5 --json -q
```

### Find a Person's Email

```bash
linkedin person email <url> [--source contactInfo|provider|contactInfoThenProvider|all] [--require-work-email] --json -q
```

- `--source contactInfo` (default) reads only the email the person shows in Contact info. It is free, and LinkedIn shows it mostly to 1st-degree connections.
- `provider`, `contactInfoThenProvider` and `all` also ask an email-finding provider. These are **paid with the user's enrichment credits**: 1 credit per lookup in which the provider finds an address, nothing otherwise. Use a paid source only when the user asks to find an email.
- For a work address at the lowest cost, use `--source contactInfoThenProvider --require-work-email`: the provider is called only when Contact info has no work address. `--require-work-email` works only with that source.

The result has `emails` (each with `address`, `source`, `type`: `work`/`personal`/`unknown`, and `status`: `valid`/`probable` on provider entries) and `providerStatus`; only `found` uses a credit. The command opens the profile and sometimes the person's current company page; both count against the account's limits.

### Find a Profile by Email

```bash
linkedin person find-by-email <email> --json -q
```

Returns `personUrl` (`null` unless found) and `providerStatus`. It uses **10 enrichment credits**, and only when a profile is found; it opens no LinkedIn page. Use it only when the user asks to find a profile by email. To read the profile, pass `personUrl` to `person fetch`.

If either command fails with `insufficientEnrichmentCredits` (exit code 3), tell the user to buy credits at https://app.linkedapi.io/enrichment.

These commands need linkedin-cli 1.4.3 or newer (`linkedin --version`; update with `npm install -g @linkedapi/linkedin-cli`).

### Endorse a Person's Skills

```bash
linkedin person endorse <url> --skill 'Project Management' --json -q
linkedin person endorse <url> --pattern manage --pattern '^scrum$' --json -q
linkedin person endorse <url> --all --json -q
```

Choose exactly one of `--skill`, `--pattern` or `--all`:
- Use `--skill` for one exact skill name; letter case and extra spaces are ignored.
- Use repeatable `--pattern` to select skills matching any of the patterns. Patterns use RE2, are case-insensitive and match anywhere in the name. Anchor with `^…$` to match a whole name. Provide 1-20 patterns, each 1-200 characters; lookaround and backreferences are unsupported.
- Use `--all` only when the user wants every skill endorsed. It omits the patterns parameter; never send an empty patterns array.

Skill names are in the profile owner's language, regardless of your own LinkedIn language. Fetch the profile with `--skills` first when you need to discover the names; a German profile may list `Projektmanagement` rather than `Project Management`.

Only **1st-degree connections** can receive endorsements. An already-endorsed skill stays endorsed and counts as success. Each successful endorsement, including an existing one, counts toward the account's `stEndorsements` limit. With `--pattern` or `--all`, check every item's `success` and `error.type` in `data`: a failed skill does not stop the others, and `limitExceeded` can affect only part of the result.

### Search People

```bash
linkedin person search [flags] --json -q
```

| Flag | Description |
|------|-------------|
| `--term` | Search keyword or phrase; required unless `--url` is given |
| `--url` | LinkedIn people search URL (`linkedin.com/search/results/people/...`), such as an anonymous viewer's `searchUrl`; overrides `--term` and the filters |
| `--limit` | Max results |
| `--first-name` | Filter by first name |
| `--last-name` | Filter by last name |
| `--position` | Filter by job position |
| `--locations` | Comma-separated locations |
| `--industries` | Comma-separated industries |
| `--current-companies` | Comma-separated current company names |
| `--previous-companies` | Comma-separated previous company names |
| `--schools` | Comma-separated school names |
| `--connection-degrees` | Comma-separated connection degrees: `1st`, `2nd`, `3rd+` |

```bash
linkedin person search --term "product manager" --locations "San Francisco" --json -q
linkedin person search --term "engineer" --current-companies "Google" --limit 20 --json -q
linkedin person search --url "https://www.linkedin.com/search/results/people/?keywords=CTO" --json -q
```

### Fetch a Company

```bash
linkedin company fetch <url> [flags] --json -q
```

Optional flags:
- `--employees` – include employees
- `--dms` – include decision makers
- `--posts` – include company posts

Employee filters (require `--employees`):

| Flag | Description |
|------|-------------|
| `--employees-limit` | Max employees to retrieve |
| `--employees-first-name` | Filter by first name |
| `--employees-last-name` | Filter by last name |
| `--employees-position` | Filter by position |
| `--employees-locations` | Comma-separated locations |
| `--employees-industries` | Comma-separated industries |
| `--employees-schools` | Comma-separated school names |
| `--employees-connection-degrees` | Comma-separated connection degrees: `1st`, `2nd`, `3rd+` |

| Flag | Description |
|------|-------------|
| `--dms-limit` | Max decision makers to retrieve (requires `--dms`) |
| `--posts-limit` | Max posts to retrieve (requires `--posts`) |
| `--posts-since` | Posts since ISO timestamp (requires `--posts`) |

```bash
# Basic company info
linkedin company fetch https://www.linkedin.com/company/name --json -q

# With employees filtered by position
linkedin company fetch https://www.linkedin.com/company/name --employees --employees-position "Engineer" --json -q

# With decision makers and posts
linkedin company fetch https://www.linkedin.com/company/name --dms --posts --posts-limit 10 --json -q
```

### Search Companies

```bash
linkedin company search [flags] --json -q
```

| Flag | Description |
|------|-------------|
| `--term` | Search keyword; required unless `--url` is given |
| `--url` | LinkedIn companies search URL (`linkedin.com/search/results/companies/...`); overrides `--term` and the filters |
| `--limit` | Max results |
| `--sizes` | Comma-separated sizes: `1-10`, `11-50`, `51-200`, `201-500`, `501-1000`, `1001-5000`, `5001-10000`, `10001+` |
| `--locations` | Comma-separated locations |
| `--industries` | Comma-separated industries |

```bash
linkedin company search --term "fintech" --sizes "11-50,51-200" --json -q
```

### Send a Message

```bash
linkedin message send <person-url> '<text>' --json -q
```

Text up to 1900 characters. Wrap the message in single quotes to avoid shell interpretation issues.

```bash
linkedin message send https://www.linkedin.com/in/username 'Hey, loved your latest post!' --json -q
```

### Inbox

To read messages use `inbox get`. Call `message get` only when you need a person's earlier history, and never repeat it to check for new messages.

Enable inbox monitoring once per account, before sending messages whose replies you need – it captures only messages that arrive after it is on:

```bash
linkedin inbox sync --json -q          # standard inbox
linkedin inbox sync --nv --json -q     # Sales Navigator inbox
```

New messages from everyone, with an advancing `--since`:

```bash
linkedin inbox get --since 2024-01-15T10:30:00Z --json -q
```

The whole known conversation with one person, including history loaded by `message get`:

```bash
linkedin inbox get --person https://www.linkedin.com/in/username --json -q
```

With `--person`, the output has `messages` and `threads`. Each thread has `historyComplete`: if it is `false` and you need earlier messages, run `message get <person-url>` once, then `inbox get --person` again. A hashed person URL (`personHashedUrl` from a message) always matches; a public URL matches only once Linked API knows it, so prefer the hashed URL when messages show `personPublicUrl: null`. Message times are whole minutes: to check for a reply, pass `--type` of your message and `--since` a few minutes before it, take the earliest `us` message in the result (the one you sent, not a later follow-up) and count a `them` message that is not earlier than it; if your message is not in the result yet, the reply is not known yet.

### Get Conversation

```bash
linkedin message get <person-url> [--since TIMESTAMP] --json -q
```

Loads the person's earlier history on the first call, which may take longer; subsequent calls are faster. Prefer `linkedin inbox get --person <url>` to read messages – use this only when you need history from before inbox monitoring was enabled.

```bash
linkedin message get https://www.linkedin.com/in/username --json -q
linkedin message get https://www.linkedin.com/in/username --since 2024-01-15T10:30:00Z --json -q
```

### Signals

These commands need linkedin-cli 1.4.0 or newer, and `listAlerts` needs 1.4.1 or newer (`linkedin --version`; update with `npm install -g @linkedapi/linkedin-cli`).

A signal makes the account watch one thing on LinkedIn on a schedule and record each new item once as an event. When the user wants to keep track of something over time – new posts by a person or company, new posts on a topic, new comments and reactions on a post, new profile viewers, connection changes, Sales Navigator alerts about the leads and accounts in a list – create a signal instead of re-running searches or fetches: a rerun spends limits every time and returns what you have already seen, while a signal reports only what is new.

| `--type` | Target flags | Reports |
|---|---|---|
| `personPosts` | `--person-url` | new posts by the person |
| `companyPosts` | `--company-url` | new posts by the company page |
| `postSearch` | `--term` (repeat for up to 3 phrases), optional filters as in `post search` (`--content-type`, `--posted-by`, `--mentioning-members`, `--mentioning-companies`, `--author-companies`, `--author-industries`) | new posts matching any phrase |
| `postEngagement` | `--post-url`, or `--my-posts` for the account's own posts | new comments and reactions |
| `profileViewers` | none | new profile viewers |
| `network` | none | accepted invitations, new connections, received invitations |
| `listAlerts` | `--list-id` of one of the account's own Sales Navigator lists (from `navigator lists`) | new Sales Navigator alerts about the list's leads and accounts |

```bash
linkedin signal create --type personPosts --person-url https://www.linkedin.com/in/username --label lead-1042 --json -q
linkedin signal create --type postSearch --term 'user onboarding' --term 'time to value' --json -q
linkedin signal create --type postEngagement --my-posts --json -q
linkedin signal create --type listAlerts --list-id <list-id> --json -q
linkedin signal list --status active --json -q
linkedin signal pause <signal-id> --json -q     # not checked and spends nothing until resumed
linkedin signal resume <signal-id> --json -q    # its first check reports what appeared while paused
linkedin signal delete <signal-id> --json -q    # checks stop; its events stay available for 90 days
```

`--label` is your own identifier (up to 64 characters), returned with the signal and every event it produces. Creating a signal that already exists returns it. A signal's first check records a silent baseline: what is already there is not reported, except that post signals report posts published since the signal was created and `listAlerts` reports alerts published since then. A `stopped` signal cannot be resumed – delete it and create it again. `signalLimitReached` (exit code 5) means the account already has the maximum number of active signals of that type: pause or delete one first.

Read events with an advancing `--since` – the `detectedAt` of the newest event you already have – and handle each event once by its `id`, skipping ids you have already processed:

```bash
linkedin signal events --since 2026-10-12T16:40:00.000Z --json -q
linkedin signal events --since 2026-10-12T16:40:00.000Z --signal-id <signal-id> --json -q
```

Always pass `--since`: without it every event of the last 90 days comes back, which can be very large. `--signal-type` and `--event-type` narrow the result further.

A `listAlerts` event (`alertPublished`) carries `alert`, exactly as `navigator alerts` returns it, plus `subjectUrn` and `subjectHashedUrl`: the lead's or account's `urn` and `hashedUrl` as `navigator lists leads` and `navigator lists accounts` return them, so match events to list members by those. LinkedIn chooses which activity raises an alert and publishes it hours later, so this is not a record of everything the members do. Watch a list the user built: lists Sales Navigator fills on its own with people the account never saved get only occasional suggested alerts. It needs an active Sales Navigator subscription (otherwise it stops with `noSalesNavigator`), and very large lists are not supported yet (`listTooLarge`); a list that is not one of the account's own, or was deleted, stops it with `targetNotFound`.

What checks spend: `network`, `profileViewers`, `postEngagement` and `listAlerts` take nothing from account limits; each `postSearch` check spends 1 of `stSearchQueries`, so put the wordings of one topic into one signal as several `--term`s; `personPosts` and `companyPosts` open the profile or company page once, then take a few `stSearchQueries` a day for the whole account and an occasional visit.

### Connection Management

#### Check connection status

```bash
linkedin connection status <url> --json -q
```

#### Send connection request

```bash
linkedin connection send <url> [--note 'text'] [--email user@example.com] --json -q
```

#### List connections

```bash
linkedin connection list [flags] --json -q
```

| Flag | Description |
|------|-------------|
| `--limit` | Max connections to return |
| `--since` | Only connections made since ISO timestamp (only works when no filter flags are used) |
| `--first-name` | Filter by first name |
| `--last-name` | Filter by last name |
| `--position` | Filter by job position |
| `--locations` | Comma-separated locations |
| `--industries` | Comma-separated industries |
| `--current-companies` | Comma-separated current company names |
| `--previous-companies` | Comma-separated previous company names |
| `--schools` | Comma-separated school names |

```bash
linkedin connection list --limit 50 --json -q
linkedin connection list --current-companies "Google" --position "Engineer" --json -q
linkedin connection list --since 2024-01-01T00:00:00Z --json -q
```

#### List pending outgoing requests

```bash
linkedin connection pending --json -q
```

#### List incoming connection requests

Invitations that others have sent to you (received requests).

```bash
linkedin connection requests --json -q
```

#### Accept an incoming request

```bash
linkedin connection accept <url> --json -q
```

#### Ignore an incoming request

```bash
linkedin connection ignore <url> --json -q
```

#### Withdraw a pending request

```bash
linkedin connection withdraw <url> [--no-unfollow] --json -q
```

By default, withdrawing also unfollows the person. Use `--no-unfollow` to keep following.

#### Remove a connection

```bash
linkedin connection remove <url> --json -q
```

### Posts

#### Fetch a post

```bash
linkedin post fetch <url> [flags] --json -q
```

| Flag | Description |
|------|-------------|
| `--comments` | Include comments |
| `--reactions` | Include reactions |
| `--comments-limit` | Max comments to retrieve (requires `--comments`) |
| `--comments-sort` | Sort order: `mostRelevant` or `mostRecent` (requires `--comments`) |
| `--comments-replies` | Include replies to comments (requires `--comments`) |
| `--reactions-limit` | Max reactions to retrieve (requires `--reactions`) |

```bash
linkedin post fetch https://www.linkedin.com/posts/username_activity-123 --json -q

# With comments sorted by most recent, including replies
linkedin post fetch https://www.linkedin.com/posts/username_activity-123 \
  --comments --comments-sort mostRecent --comments-replies --json -q
```

#### Search posts

```bash
linkedin post search [flags] --json -q
```

| Flag | Description |
|------|-------------|
| `--term` | Search keyword or phrase, up to 50 characters |
| `--limit` | Max results to return, up to 100 |
| `--from-members` | People whose posts to keep |
| `--from-companies` | Companies whose posts to keep |
| `--mentioning-members` | People the post must mention |
| `--mentioning-companies` | Companies the post must mention |
| `--author-companies` | Companies the author works at |

Each actor flag is a comma-separated list. An element is `name` or `name:identifier`, where the identifier is a URN or LinkedIn URL of that person or company and pins the filter to exactly them. A name alone may match a namesake. When an entry cannot be applied, the action fails with `filterNotApplied`; correct or remove it rather than retrying.

```bash
linkedin post search --term "ai" --from-members "Bill Gates,Example Person:urn:li:member:123456789" --json -q
```

#### Create a post

```bash
linkedin post create '<text>' [flags] --json -q
```

| Flag | Description |
|------|-------------|
| `--company-url` | Post on behalf of a company page (requires admin access) |
| `--attachments` | Attachment as `url:type` or `url:type:name`. Types: `image`, `video`, `document`. Can be specified multiple times. |
| `--mention` | One mention, bound to `@[key]` in the text. Format below. Can be specified multiple times, up to 20. |

Attachment limits: up to 9 images, or 1 video, or 1 document. Cannot mix types.

Mention format — write `@[key]` in the text, then describe that key with `--mention` as `key:name` or `key:name:identifier`. Everything after the second `:` is the identifier, so its own colons need no escaping. The identifier is optional and is one of `urn:li:member:<id>`, `urn:li:organization:<id>`, a hashed profile URL, or a hashed company URL; without it LinkedIn's first suggestion for `name` is used, which may not be the entity you meant. Every `@[key]` must have a matching `--mention` and vice versa, and keys cannot repeat.

```bash
linkedin post create 'Excited to share our latest update!' --json -q

# With a document
linkedin post create 'Our Q4 report' \
  --attachments "https://example.com/report.pdf:document:Q4 Report" --json -q

# Mentioning a person
linkedin post create 'Huge thanks to @[author] for the write-up!' \
  --mention "author:Example Person:urn:li:member:123456789" --json -q

# Post as a company
linkedin post create 'Company announcement' \
  --company-url https://www.linkedin.com/company/name --json -q
```

#### Repost a post

```bash
linkedin post repost <url> [flags] --json -q
```

| Flag | Description |
|------|-------------|
| `--text` | Your own commentary (up to 3000 characters). Without it the post is reposted as is. |
| `--mention` | One mention, bound to `@[key]` in `--text`. Same format as for `post create`. Can be specified multiple times, up to 20. |

The repost's own `postUrl` and `postUrn` come back, not those of the post you reposted. They are empty when the repost was published but LinkedIn did not return its address — do not retry, the repost is already live.

`alreadyReposted` is returned only when LinkedIn refuses an instant repost (one without `--text`). LinkedIn does not always refuse a repeat repost: a repost of your own post, or a repost with commentary, can be published again. Keep track of what you have already reposted instead of relying on this error.

```bash
linkedin post repost https://www.linkedin.com/posts/username_activity-123 --json -q

# With commentary
linkedin post repost urn:li:activity:1234567890123456789 \
  --text 'Worth reading, especially the part on onboarding.' --json -q
```

#### React to a post

```bash
linkedin post react <url> --type <reaction> [--company-url <url>] --json -q
```

Reaction types: `like`, `love`, `support`, `celebrate`, `insightful`, `funny`.

```bash
linkedin post react https://www.linkedin.com/posts/username_activity-123 --type like --json -q

# React on behalf of a company
linkedin post react https://www.linkedin.com/posts/username_activity-123 --type celebrate \
  --company-url https://www.linkedin.com/company/name --json -q
```

#### Comment on a post

```bash
linkedin post comment <url> '<text>' [--company-url <url>] --json -q
```

Text up to 1000 characters.

```bash
linkedin post comment https://www.linkedin.com/posts/username_activity-123 'Great insights!' --json -q

# Comment on behalf of a company
linkedin post comment https://www.linkedin.com/posts/username_activity-123 'Well said!' \
  --company-url https://www.linkedin.com/company/name --json -q
```

### Statistics

```bash
# Social Selling Index
linkedin stats ssi --json -q

# Performance analytics (profile views, post impressions, search appearances)
linkedin stats performance --json -q

# API usage for a date range
linkedin stats usage --start 2024-01-01T00:00:00Z --end 2024-01-31T00:00:00Z --json -q

# Who viewed your profile
linkedin stats viewers --limit 50 --json -q

# Only views since a moment
linkedin stats viewers --since 2026-08-01T00:00:00Z --json -q
```

Each viewer is either `identified` — carrying `name`, `publicUrl` and `urn` (a member URN, `null`
when LinkedIn does not expose it) — or `anonymous`, carrying only the `description` LinkedIn showed
and a `searchUrl` you can pass to `linkedin person search --url` (linkedin-cli 1.2.24 or newer) to look for them. Viewers come
newest first, and `viewedAt` is an estimate derived from the relative age LinkedIn displays.

### Sales Navigator

Requires a LinkedIn Sales Navigator subscription. Person and company lookups accept public or hashed LinkedIn URLs.

#### Fetch person

```bash
linkedin navigator person fetch <url> --json -q
```

#### Search people

```bash
linkedin navigator person search [flags] --json -q
```

| Flag | Description |
|------|-------------|
| `--term` | Search keyword or phrase; required unless `--url` is given |
| `--url` | Sales Navigator people search URL (`linkedin.com/sales/search/people/...`); overrides `--term` and the filters |
| `--limit` | Max results |
| `--first-name` | Filter by first name |
| `--last-name` | Filter by last name |
| `--position` | Filter by job position |
| `--locations` | Comma-separated locations |
| `--industries` | Comma-separated industries |
| `--current-companies` | Comma-separated current company names |
| `--previous-companies` | Comma-separated previous company names |
| `--schools` | Comma-separated school names |
| `--years-of-experience` | Comma-separated ranges: `lessThanOne`, `oneToTwo`, `threeToFive`, `sixToTen`, `moreThanTen` |
| `--connection-degrees` | Comma-separated connection degrees: `1st`, `2nd`, `3rd+`, `groupMembers` |

```bash
linkedin navigator person search --term "VP Marketing" --locations "United States" --json -q
linkedin navigator person search --term "CEO" --years-of-experience "moreThanTen" --json -q
```

#### Fetch company

```bash
linkedin navigator company fetch <url> [flags] --json -q
```

Optional flags:
- `--employees` – include employees
- `--dms` – include decision makers

Employee filters (require `--employees`):

| Flag | Description |
|------|-------------|
| `--employees-limit` | Max employees to retrieve |
| `--employees-first-name` | Filter by first name |
| `--employees-last-name` | Filter by last name |
| `--employees-positions` | Comma-separated positions |
| `--employees-locations` | Comma-separated locations |
| `--employees-industries` | Comma-separated industries |
| `--employees-schools` | Comma-separated school names |
| `--employees-years-of-experience` | Comma-separated experience ranges |
| `--employees-connection-degrees` | Comma-separated connection degrees: `1st`, `2nd`, `3rd+`, `groupMembers` |
| `--dms-limit` | Max decision makers to retrieve (requires `--dms`) |

```bash
linkedin navigator company fetch https://www.linkedin.com/sales/company/97ural --employees --dms --json -q
linkedin navigator company fetch https://www.linkedin.com/sales/company/97ural \
  --employees --employees-positions "Engineer,Designer" --employees-locations "Europe" --json -q
```

#### Search companies

```bash
linkedin navigator company search [flags] --json -q
```

| Flag | Description |
|------|-------------|
| `--term` | Search keyword; required unless `--url` is given |
| `--url` | Sales Navigator companies search URL (`linkedin.com/sales/search/company/...`); overrides `--term` and the filters |
| `--limit` | Max results |
| `--sizes` | Comma-separated sizes: `1-10`, `11-50`, `51-200`, `201-500`, `501-1000`, `1001-5000`, `5001-10000`, `10001+` |
| `--locations` | Comma-separated locations |
| `--industries` | Comma-separated industries |
| `--revenue-min` | Min annual revenue in M USD: `0`, `0.5`, `1`, `2.5`, `5`, `10`, `20`, `50`, `100`, `500`, `1000` |
| `--revenue-max` | Max annual revenue in M USD: `0.5`, `1`, `2.5`, `5`, `10`, `20`, `50`, `100`, `500`, `1000`, `1000+` |

```bash
linkedin navigator company search --term "fintech" --sizes "11-50,51-200" --json -q
linkedin navigator company search --term "logistics" --revenue-min 10 --revenue-max 100 --locations "United States" --json -q
```

#### Send InMail

```bash
linkedin navigator message send <person-url> '<text>' --subject '<subject>' --json -q
```

Text up to 1900 characters. Subject up to 80 characters.

```bash
linkedin navigator message send https://www.linkedin.com/in/username \
  'Would love to chat about API integrations' --subject 'Partnership Opportunity' --json -q
```

#### Get Sales Navigator conversation

```bash
linkedin navigator message get <person-url> [--since TIMESTAMP] --json -q
```

Prefer `linkedin inbox get --person <url> --type nv` to read Sales Navigator messages; use this only when you need the person's earlier history.

### Sales Navigator saved leads, accounts, lists and searches

These commands need linkedin-cli 1.2.26 or newer (`linkedin --version`; update with `npm install -g @linkedapi/linkedin-cli`).

Plus plan required. IDs are strings.

```bash
linkedin navigator alerts --limit 50 --sort latest --json -q
linkedin navigator alerts --list-id <list-id> --json -q
linkedin navigator alerts --subject '<hashed-url-or-subject-urn>' --subject '<another-identity>' --json -q
linkedin navigator person save <url> [--list-id <list-id>] --json -q
linkedin navigator person unsave <url> --json -q
linkedin navigator company save <url> [--list-id <list-id>] --json -q
linkedin navigator company unsave <url> --json -q
linkedin navigator lists --type <lead|account> --json -q
linkedin navigator lists create --type <lead|account> --name 'Prospects' [--description 'Notes'] --json -q
linkedin navigator lists delete <list-id> --json -q
linkedin navigator lists leads <list-id> [--limit 25] --json -q
linkedin navigator lists accounts <list-id> [--limit 25] --json -q
linkedin navigator person remove-from-list <url> --list-id <list-id> --json -q
linkedin navigator company remove-from-list <url> --list-id <list-id> --json -q
linkedin navigator lists rename <list-id> --name 'New name' --json -q
linkedin navigator saved-searches --type <lead|account> --json -q
linkedin navigator saved-searches create '<search-url>' --type <lead|account> [--name 'Heads of Sales'] --json -q
linkedin navigator saved-searches delete <saved-search-id> --json -q
```

Alerts also accept `--category lead|account`, `--types` (comma-separated or a JSON array), `--since` (inclusive ISO timestamp), and `--exclude-suggested`. `--subject` is repeatable: each occurrence is exactly one recognised hashed LinkedIn URL, Sales Navigator subject URN, or `urn:li:member:<id>` / `urn:li:organization:<id>` as `navigator lists leads` and `navigator lists accounts` return it in `urn` (these two forms need linkedin-cli 1.4.1 or newer). These identities can contain commas, so never split them or pass a JSON array. An empty subject list is unrestricted. Subjects are ORed; the other filters are ANDed. Public URL handles cannot identify subjects for this filter. `--list-id` requires `--sort latest`.

List-member limits are 1–1000 (default 25). Removing membership keeps the subject saved and in other lists; removing an absent membership succeeds. Unsave removes the saved state and all memberships. Deleting a list keeps its members saved. Rename trims its name (1–75 characters, no line breaks), returns `listAlreadyExists` for a duplicate and `listNotRenamable` for system lists. Saved searches require a copied `/sales/search/people` (lead) or `/sales/search/company` (account) URL matching `--type`; `--name` (trimmed, 1–256 characters, one line) renames the new search; without it Sales Navigator names it, e.g. by its keywords. A name already used by a saved search of the same type returns `savedSearchAlreadyExists`, a full catalog `savedSearchLimitReached`; `savedSearchRenameUnconfirmed` means the search was saved under Sales Navigator's name and kept. Deleted or foreign IDs return `savedSearchNotFound`.


### Recruiter Lite

Requires a LinkedIn Recruiter Lite seat and Linked API's Plus plan. These commands need linkedin-cli 1.3.0 or newer (`linkedin --version`; update with `npm install -g @linkedapi/linkedin-cli`). Keep only one Recruiter session open for the account. Use Recruiter profile URLs (`https://www.linkedin.com/talent/profile/…`), never public `/in/…` URLs. Project IDs are strings.

```bash
linkedin recruiter person search [--term <text>] [--url <search-url>] [--limit 25] [filters] --json -q
linkedin recruiter person fetch <url> [--no-basic-info] [--recruiting-activity] --json -q
linkedin recruiter projects [--limit 25] --json -q
linkedin recruiter projects candidates <project-id> [--stage <stage>] [--limit 25] --json -q
linkedin recruiter person save <url> --project-id <project-id> --json -q
linkedin recruiter projects create --name "Project name" --json -q
linkedin recruiter projects rename <project-id> --name "New name" [--description "Description"] --json -q
linkedin recruiter projects archive <project-id> --json -q
linkedin recruiter message send <person-url> "Text" --subject "Subject" --json -q
linkedin recruiter message send --thread-id <thread-id> "Reply text" --json -q
linkedin inbox sync --rc --json -q
linkedin inbox get --type rc --json -q
linkedin inbox get --type rc --person <recruiter-url> --json -q
```

Search accepts a nonblank `--term`, filters alone, or `--url` copied from a Recruiter search (`https://www.linkedin.com/talent/search?…`). `--url` is exclusive with `--term` and every filter flag. A scope selector or false checkbox alone is not search criteria. Search, project and candidate limits are 1–1000, default 25. Candidate stage is `uncontacted`, `contacted`, `replied` or `archived`; omit it to read all stages. Fetch reads basic information by default; `--no-basic-info` turns it off (`--basic-info` turns it on). Recruiting activity defaults off; use `--recruiting-activity` or `--no-recruiting-activity`.

Filter lists are comma-separated or a JSON array of strings when a value contains commas, following List Flags above.

| Flag | Filter / values |
| --- | --- |
| `--job-titles <list>` | `jobTitles` — String list |
| `--job-titles-scope <scope>` | `jobTitlesScope` — Title/company scope below |
| `--locations <list>` | `locations` — String list |
| `--locations-scope <scope>` | `locationsScope` — Location scope below |
| `--postal-code <code>` and `--postal-code-radius-miles <miles>` | `postalCode` — `code` required when postal filter is present; radius optional: 1, 5, 10, 25, 50, 100, 200 |
| `--skills <list>` | `skills` — String list |
| `--has-passed-skill-assessment` / `--no-has-passed-skill-assessment` | `hasPassedSkillAssessment` — Boolean |
| `--companies <list>` | `companies` — String list |
| `--companies-scope <scope>` | `companiesScope` — Title/company scope below |
| `--current-companies <list>` | `currentCompanies` — String list |
| `--past-companies <list>` | `pastCompanies` — String list; intentionally `pastCompanies`, not NV's `previousCompanies` |
| `--company-sizes <list>` | `companySizes` — Company-size enum list below |
| `--schools <list>` | `schools` — String list |
| `--graduation-years-from <year>`, `--graduation-years-to <year>` | `graduationYears` — Integer range, 1900–2100; either bound or both |
| `--industries <list>` | `industries` — String list |
| `--job-functions <list>` | `jobFunctions` — Job-function enum list below |
| `--seniority <list>` | `seniority` — Seniority enum list below |
| `--years-of-experience-from <years>`, `--years-of-experience-to <years>` | `yearsOfExperience` — Integer range, 0–30; either bound or both; zero is preserved |
| `--first-names <list>` | `firstNames` — String list; plural unlike NV's scalar `firstName` |
| `--last-names <list>` | `lastNames` — String list; plural unlike NV's scalar `lastName` |
| `--profile-languages <list>` | `profileLanguages` — LinkedIn language codes, e.g. `en`, `es`, `in` (Indonesian), `_o` (Other); never language names |
| `--recently-joined <list>` | `recentlyJoined` — Recently-joined enum list below |
| `--network-relationships <list>` | `networkRelationships` — `1st`, `2nd`, `groupMembers`, `3rd+` |
| `--is-military-veteran` / `--no-is-military-veteran` | `isMilitaryVeteran` — Boolean |
| `--groups <list>` | `groups` — String list |
| `--recruiting-activity-type <type>`, `--recruiting-activity-period <period>` | `recruitingActivity` — Type required when activity filter is present; period optional; enums below |
| `--projects <list>` | `projects` — Project names, not project IDs |
| `--notes <list>` | `notes` — String list |
| `--hide-previously-viewed` / `--no-hide-previously-viewed` | `hidePreviouslyViewed` — Boolean |

Title/company scopes: `currentOrPast`, `current`, `pastNotCurrent`, `past`. Location scopes: `current`, `currentOrOpenToRelocate`, `openToRelocateOnly`. Company sizes: `selfEmployed`, `1-10`, `11-50`, `51-200`, `201-500`, `501-1000`, `1001-5000`, `5001-10000`, `10001+`. Seniority: `unpaid`, `training`, `entry`, `senior`, `manager`, `director`, `vp`, `cxo`, `partner`, `owner`. Recently joined: `1day`, `2to7days`, `8to14days`, `15to30days`, `1to3months`. Recruiting activity types: `messages`, `notes`, `projects`, `resumes`, `reviews`; periods: `anytime`, `pastDay`, `pastWeek`, `pastTwoWeeks`, `pastThreeMonths`, `pastSixMonths`, `pastYear`, `pastTwoYears`. Job functions use the exact choices shown by `linkedin recruiter person search --help`.

Boolean filter flags accept `--no-…` to leave the checkbox off; this is not an inverse filter. Ranges accept either bound or both and require `from <= to`; preserve 0 years of experience. A radius needs `--postal-code`; an activity period needs `--recruiting-activity-type`.

Project names are 1–100 characters on one line. Description allows up to 2000 characters; omit it to leave unchanged. Create sets only the name. Creation is not idempotent: after a failure, check your projects before creating again (a duplicate can only be archived). Archive keeps the project rather than deleting it.

New InMail requires a person URL, subject (1–200 characters, one line), and text (1–1900 characters). A reply uses `--thread-id` and text only: no person URL and no subject. Paid InMail is disabled by default. `--allow-paid-credit` explicitly enables it; a paid InMail credit is spent only when this flag is true. Turn on --allow-paid-credit only when the user has explicitly approved spending a paid InMail credit on this message; on inMailCreditRequired, ask the user instead of retrying with --allow-paid-credit on. Never retry a send automatically. After an `unexpectedError`, check the conversation before sending again.

Enable Recruiter inbox monitoring once with `inbox sync --rc` (exclusive with `--nv`). Only messages arriving after monitoring is enabled are captured. Use `inbox get --type rc` with an advancing `--since`. Recruiter messages identify the person with `personRecruiterUrl`; `personHashedUrl`, `personUrn` and deprecated `personUrl` are null. `personRecruiterUrl` is nullable on other types. A Recruiter profile URL works with `--person`. Omitting `--type` returns all inbox types.

For `rc.doForPeople`, use `linkedin workflow run` with a custom workflow; it has no dedicated command.

### Custom Workflows

Execute a custom workflow definition from a file, stdin, or inline:

```bash
# From file
linkedin workflow run --file workflow.json --json -q

# From stdin
cat workflow.json | linkedin workflow run --json -q

# Inline
echo '{"actions":[...]}' | linkedin workflow run --json -q
```

Check workflow status or wait for completion:

```bash
linkedin workflow status <id> --json -q
linkedin workflow status <id> --wait --json -q
```

See [Building Workflows](https://linkedapi.io/docs/building-workflows/) for the workflow JSON schema.

### Changelog

Read what is new in Linked API. Check it before telling the user that something is not supported yet – the capability may have shipped recently. No authentication is needed:

```bash
linkedin changelog --json -q                       # Every release, newest first
linkedin changelog --since 2026-10-01 --json -q    # Releases from that week on
```

The JSON is the changelog itself, not the usual `success`/`data` envelope: `entries` holds releases, each with a `date` (the Monday of its week) and `items` with `title`, `body` and `docs` (a path on https://linkedapi.io). A release counts as shipped at the end of its week, so `--since` in the middle of a week still returns that week's release – deduplicate by `date`. A malformed `--since` exits with code 5 and the server's message.

### Account Management

```bash
linkedin account list                            # List accounts (* = active)
linkedin account switch "Name"                   # Switch active account
linkedin account rename "Name" --name "New Name" # Rename account
linkedin reset                                   # Remove active account
linkedin reset --all                             # Remove all accounts
```

## Important Behavior

- **Sequential execution.** All operations for an account run one at a time. Multiple requests queue up.
- **Not instant.** A real browser navigates LinkedIn – expect 30 seconds to several minutes per operation.
- **Timestamps in UTC.** All dates and times are in UTC.
- **Single quotes for text arguments.** Use single quotes around message text, post text, and comments to avoid shell interpretation issues with special characters.
- **Action limits.** Per-account limits are configurable on the platform. A `limitExceeded` error means the limit was reached.
- **URL normalization.** All LinkedIn URLs in responses are normalized to `https://www.linkedin.com/...` format without trailing slashes.
- **Null fields.** Fields that are unavailable are returned as `null` or `[]`, not omitted.
