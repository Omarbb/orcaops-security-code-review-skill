---
name: orcaops-security-code-review
description: Use when someone asks for an OrcaOps security code review or code security scan of a GitHub or GitLab repository. Collects the required and optional details, checks them, confirms, then starts the review.
---

# OrcaOps security code review request

The OrcaOps Security Code Review is an automated review workflow that runs on the organisation's own server. Specialist AI reviewers read the repository: source code, dependencies, the CI/CD pipeline, auth and business logic, and the organisation's secure SDLC baseline. The result is an OrcaOps branded PDF report with severity-ranked findings, sent by email. When the repository is linked to a space in the organisation's ticket tracker, each finding of Medium severity or higher also becomes its own ticket.

Your job is to collect a complete request, check it, get the user's go-ahead, and start the review. You do not review code yourself under this skill, and the tools never return findings. The report arrives by email.

## What to collect

Ask for what is missing in one message, not one question at a time. Never guess a value. Never fill in an email address or a space key the user did not give.

Required:

| Field | What it is |
|---|---|
| `repoUrl` | Full address of the repository, for example `https://gitlab.example.com/group/project`. Only github.com, gitlab.com and the hosts the administrator has allowed are accepted. |
| `email` | The user's own work email address. The confirmation email and the report go there. Only the email domains the administrator has allowed are accepted. |

Optional. Offer each one once, with its default, and accept "use the defaults":

| Field | What it is | If not given |
|---|---|---|
| `platform` | `GitHub` or `GitLab` | Worked out from the address |
| `branch` | Branch to review | `main` |
| `reviewPaths` | Files or folders to review, separated by commas | The whole repository. Say that a large repository takes longer and costs more. |
| `trackerSpace` | Key of the ticket tracker space that gets the tickets | The space saved for the repository. With none, no tickets are opened and the report goes by email only. |
| `assignTo` | `owner` (the space owner) or `me` (the requester) | `owner` |
| `poEmail` | Product owner's work email. Used when the repository has no tracker space. | The report goes to the requester only |

## Steps

1. Find the two MCP tools: `check_security_review_request` and `start_security_review`. Their full names carry a server prefix. If they are not available, go to "Without the MCP server".
2. Call `check_security_review_request` with what you have. Send an empty string for anything the user has not given. It starts nothing and sends no email.
3. Read the result:
   - `missing`: ask the user for each field, using the `ask` text.
   - `problems`: tell the user each problem in plain words and ask for a corrected value.
   - `optionalNotSet`: ask each `ask` question once, unless the user already said to use the defaults.
   - Check again after every change, until `ok` is true.
4. When `ok` is true, show the `summary` exactly, and ask: "Start this review?" The summary says which tracker space gets the tickets. A space saved for the repository always wins over a typed one, so point that out if the user typed a different space.
5. Only after a clear yes, call `start_security_review` with the same values and `confirmed` set to `yes`. If the user changes anything, check again first.
6. Tell the user what `nextStep` says: a confirmation email was sent, they must open it, press **Answer**, choose **Yes** and press **Submit** within 30 minutes. Nothing is scanned before that. The PDF report then arrives by email, usually in 10 to 20 minutes.

## Rules

- Never call `start_security_review` without the user's clear yes to the summary in this conversation. A request such as "scan my repo" is not that yes.
- Never set `confirmed` to `yes` on the user's behalf, and never retry a start that returned `started: false` without fixing what it reported.
- One start per confirmation. Do not start the same review twice because the first answer was slow.
- Do not ask for, accept or pass on tokens, passwords or API keys. Repository access is set up once by the administrator. If the user pastes a secret, tell them to revoke it and do not repeat it.
- Do not promise findings in the chat. If the user asks where the results are, they are in the email and, when a space is linked, in the ticket tracker.
- If the user says they did not get the confirmation email, ask them to check junk mail and the address in the summary. Start again only if they ask, after 30 minutes have passed.
- If a tool call fails, say so plainly and point the user to the web request form. Do not invent a result.

## Without the MCP server

If the two tools are not available, do not try to reach the review service another way. Collect the same fields, show them as a short list, and send the user to the web request form to enter them. The form asks for the same fields and sends the same confirmation email.

To connect the MCP server in Claude Code, the user needs the server address and the access token from the administrator. Never ask them to paste the token into the chat. They run this themselves in a terminal:

```bash
claude mcp add --transport http orcaops-security-review MCP_SERVER_ADDRESS \
  --header "Authorization: Bearer THE_TOKEN"
```

## Addresses

The administrator fills these in before handing the skill to a team. They are left empty in the public copy on purpose.

- Web request form: `FORM_ADDRESS`
- MCP server: `MCP_SERVER_ADDRESS`

If an address above still reads `FORM_ADDRESS` or `MCP_SERVER_ADDRESS`, you do not know it. Tell the user to ask their administrator for it. Never make one up.
