# OrcaOps Security Code Review skill

A skill for Claude, made by OrcaOps, that asks for an OrcaOps security code review of a GitHub or GitLab repository.

You tell Claude which repository to review. Claude asks for anything that is missing, checks the request, shows you a
summary and starts the review only after you say yes. Specialist AI reviewers then check the source code, the
dependencies, the CI/CD pipeline, auth and business logic, and your organisation's secure SDLC baseline. You get an
OrcaOps branded PDF report with severity-ranked findings by email. When the repository is linked to a space in your
ticket tracker, each finding of Medium severity or higher also becomes its own ticket.

The skill does not review code itself and never shows findings in the chat. It only makes the request.

## Before you start

This skill is the front door to the OrcaOps Security Code Review workflow. It needs that workflow running at your
organisation. The workflow is not in this repository. Your administrator gives you two addresses:

- the web request form
- the MCP server, with its access token

Without the MCP server the skill still helps: it collects the details and sends you to the web form.

## What you need

- Claude Code, the Claude desktop app, or claude.ai on a plan that allows custom skills.
- A work email address on a domain your administrator has allowed. The confirmation email and the report go there.
- A repository on github.com, gitlab.com or a host your administrator has allowed, which the review service can read.

## Download

Pick one.

**With git**

```bash
git clone https://github.com/Omarbb/orcaops-security-code-review-skill.git
```

**Without git**

1. Open <https://github.com/Omarbb/orcaops-security-code-review-skill>.
2. Open the file `orcaops-security-code-review.zip` and press **Download raw file**.

That zip holds only the skill folder and is ready to upload to Claude.

## Install

### Claude Code

Copy the skill folder into your personal skills folder. It is then available in every project.

macOS or Linux:

```bash
mkdir -p ~/.claude/skills
cp -r orcaops-security-code-review-skill/orcaops-security-code-review ~/.claude/skills/
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse orcaops-security-code-review-skill\orcaops-security-code-review "$HOME\.claude\skills\"
```

To share it with one project only, copy the folder to `.claude/skills/` inside that project instead.

Start a new Claude Code session. Type `/` and you should see `orcaops-security-code-review` in the list.

### claude.ai and the Claude desktop app

1. Go to <https://claude.ai/customize/skills>. In the desktop app, choose **Customize** in the sidebar, then **Skills**.
2. Press **Add**, then **Upload skill**. If the menu shows **Upload plugin** instead, choose that.
3. Drop in `orcaops-security-code-review.zip`.
4. Make sure the skill is switched on.

If you cannot upload skills, an owner of your Claude organisation has to allow it.

## Connect the MCP server (optional, recommended)

The MCP server gives Claude two tools: one that checks a request and one that starts the review. Get the server
address and the access token from your administrator. Type the token into your own terminal. Do not paste it into a
chat.

In Claude Code:

```bash
claude mcp add --transport http orcaops-security-review MCP_SERVER_ADDRESS \
  --header "Authorization: Bearer THE_TOKEN"
```

Replace `MCP_SERVER_ADDRESS` and `THE_TOKEN` with what your administrator gave you. Then run `/mcp` in Claude Code and
check that `orcaops-security-review` shows as connected.

The server takes a fixed token, not a sign-in page. Use it from Claude Code or another client that can send a request
header. Where that is not possible, use the skill without the server.

## Use it

Ask in plain words, for example:

> Run an OrcaOps security code review on https://gitlab.example.com/group/project. My email is name@example.com.

Or type `/orcaops-security-code-review` in Claude Code.

What happens next:

1. Claude asks for anything that is missing. The repository address and your email are required.
2. Claude offers the optional details once: branch, files or folders to review, ticket tracker space, who gets the
   tickets, and the product owner's email. You can answer "use the defaults".
3. Claude shows a summary of what will run and asks "Start this review?".
4. After you say yes, you get a confirmation email. Open it, press **Answer**, choose **Yes** and press **Submit**
   within 30 minutes. Nothing is scanned before that.
5. The PDF report arrives by email, usually 10 to 20 minutes later.

### The details Claude asks for

| Detail | Required | If you leave it out |
|---|---|---|
| Repository address | Yes | |
| Your work email | Yes | |
| Platform, GitHub or GitLab | No | Worked out from the address |
| Branch | No | `main` |
| Files or folders to review | No | The whole repository. A large repository takes longer and costs more. |
| Ticket tracker space key | No | The space saved for the repository. With none, no tickets are opened. |
| Who gets the tickets, the space owner or you | No | The space owner |
| Product owner email | No | The report goes to you only |

A space that is already saved for a repository always wins over one you type.

### Without the MCP server

Claude collects the same details, lists them, and points you to the web request form. You enter them there. The form
sends the same confirmation email.

## If something goes wrong

| What you see | What to do |
|---|---|
| The skill is not in the list | Check the file is at `~/.claude/skills/orcaops-security-code-review/SKILL.md`, then start a new session. |
| Claude says the tools are not available | The MCP server is not connected. Run `/mcp` in Claude Code, or use the web form. |
| "The host is not on the allowed list" | Only github.com, gitlab.com and the hosts your administrator allowed are accepted. Ask them to add yours. |
| "The report can only go to ..." | Give a work email address on an allowed domain. |
| No confirmation email | Check junk mail and the address in the summary. The request expires after 30 minutes. Then ask again. |
| No report after an hour | Tell your administrator the repository address and the time you confirmed. |

## For the administrator

- The public copy holds no addresses. Before you hand the skill to your team, open
  `orcaops-security-code-review/SKILL.md`, go to the **Addresses** section near the end, and replace `FORM_ADDRESS` and
  `MCP_SERVER_ADDRESS` with your own. Then rebuild the zip:
  `zip -r orcaops-security-code-review.zip orcaops-security-code-review`
- Keep your filled-in copy in a private place. Do not push your addresses to a public repository.
- The skill holds no passwords, tokens or keys. Keep it that way.
- Everyone who has the MCP token can ask for reviews. The confirmation email is what proves who asked. To take access
  away, change the token on the server and hand out the new one.
