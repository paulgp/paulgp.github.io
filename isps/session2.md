---
layout: default
title: "ISPS Session 2: a verifiable workflow"
permalink: /isps/session2/
---

# A verifiable workflow

*Using AI in Your Social Science Research, Session 2 (ISPS, 3 December 2026)*

This page collects the prompts from the session, organized around making a project remember things for you. There are three pieces. **Judgment** means stating your preferences before the work starts, in a `CLAUDE.md` file. **Precision** means giving the agent the context that prevents miscommunication, with the codebook stored alongside the data. **Verification** means keeping a history you can check, through git and GitHub issues, commits, and pull requests.

## Setup

You need [git](https://git-scm.com/downloads), which most Macs already have, and the [GitHub CLI](https://cli.github.com) (a `.pkg` installer for Mac, `.msi` for Windows, or `brew install gh`). Log in once:

```sh
gh auth login --web --git-protocol https --clipboard
```

This copies a one-time code to your clipboard and opens a browser page; paste the code and click Authorize. You don't need SSH keys. If you don't use a terminal, open the Code tab in the Claude desktop app and run the same command in its Terminal pane (Ctrl+\`).

## Start the project

We all build the same project: has Congress polarized, and when did it start? Make a folder and start your agent inside it, never in your home folder:

```sh
mkdir polarization && cd polarization
claude          # or: codex
```

Then paste:

```
Here's my project idea: Has Congress polarized, and when did it start?
Using Voteview's public data on every member of Congress (DW-NOMINATE).
Set up git in this folder and create a private GitHub repo called
polarization with gh. Write a short CLAUDE.md: what the project is about,
where data goes, and how we work. Include: "For big changes, work on a
branch and open a pull request." Then commit and push.
```

To use your own project instead, replace the first two sentences. When it finishes, you should have two new files (`CLAUDE.md` and `.gitignore`), one commit whose message says why (check with `git log`), and the `CLAUDE.md` visible at `github.com/<you>/polarization`. If `gh` says you aren't logged in, run the login command above. If the repository name is taken, ask for `polarization-2`.

## Your preferences

There are two `CLAUDE.md` files. The global one, `~/.claude/CLAUDE.md`, applies to every project: your languages, packages, plotting style, and how much explanation you want. The project one, `./CLAUDE.md`, holds what's specific to this project, like the fact that `party_code` 100 means Democrat. Codex reads `AGENTS.md` in the same two places. You don't need to write either by hand:

```
Interview me, one question at a time and at most 5 questions, about how I
like to work: languages and packages, plotting style, how careful to be,
how much to explain. Then write my global ~/.claude/CLAUDE.md. Keep it short.
Show it to me before saving.
```

When the agent makes the same mistake twice, tell it to add a rule to `CLAUDE.md` so it doesn't happen again.

## Why the data goes in a database

A CSV doesn't know what its columns mean. In Voteview's members file, `party_code` is a number (100 for Democrats, 200 for Republicans), Presidents appear as rows, and the codebook's `number_of_votes` is the file's `nominate_number_of_votes`. The votes file has 26.4 million rows, about 25 times what Excel can open, and its `cast_code` uses 1 for Yea and 6 for Nay. An agent that doesn't know this will guess, and the code will still run. Those are the expensive errors. The fix is to keep the codebook in the repo and have a script write it into a DuckDB database as a comment on every column, so the meaning comes back whenever the database is rebuilt.

The database helps in three other ways. First, it's fast: DuckDB counts all 26.4 million votes in 0.2 seconds on a laptop, reading straight from the CSV. Second, it keeps related tables in one place. Members, roll calls, and individual votes are separate files from Voteview, but they share identifiers (Congress, chamber, and the member's `icpsr` ID), so in one database file the agent can join them directly; attaching each member's party to the 21.8 million House votes takes a single query. Third, it's a single source of truth that enforces its own rules. You can declare that `congress` is an integer, that `chamber` must be one of House, Senate, or President, and that each member appears once per Congress and chamber. The database then rejects a row that breaks them, whether a typo like `'house'` or a duplicate member, instead of letting it flow quietly into every analysis downstream.

## Issue in, pull request out

The checks go in the issue, before the work starts. File this on your repo (Issues, then New issue):

```
Download the Voteview members file and build a database

We need the Voteview members data in a database whose columns explain themselves.

- Download https://voteview.com/static/data/out/members/HSall_members.csv into data/raw/
  and make it read-only (it is not committed).
- Save the codebook (https://voteview.com/articles/data_help_members) as
  context/voteview-codebook.md, plus the party codes
  (https://voteview.com/articles/data_help_parties) as context/party-codes.csv.
- Write build/01_members.py that creates data/project.duckdb with a members table.
  Put a comment on the table (source URL, download date) and on every column,
  taken from the codebook.

In the pull request, so I can check it:
- Report how many rows were loaded.
- For party_code, quote the codebook's line next to the column comment you wrote.
- Note anywhere the codebook and the file disagree.

Work on a branch and open a pull request. Don't merge.
```

Then tell the agent:

```
Read issue #1 with gh and do it.
```

Reviewing the pull request doesn't require knowing the dataset. Open its Files changed tab and check a claim against its source. Does the row count it reports match the file (51,064 rows; `wc -l` counts the header too)? Does the `party_code` comment say what the codebook says? Then merge it, or ask for changes. There's no separate file of decisions: the reasons live in the issue, the commit messages, and the pull request.

Your agent also saves every session on your machine, in `~/.claude/projects/` (Codex: `~/.codex/sessions/`), and you can ask it to search them. But that log stays on one computer and your coauthors can't see it. The commit history is the record that travels.

## Before December 10

1. Write your global `CLAUDE.md` with the interview prompt above.
2. Put your own project's codebook, or your notes on the data, in its repo.
3. File one issue on that repo with the check written into it. If you want to go further, have the agent do it on a branch and open a pull request.

## Using an app instead of the terminal

In the Claude desktop app, use the Code tab rather than Chat or Cowork: open the folder and paste the same prompts. Chat can read a GitHub repo but can't run code or open pull requests, and Cowork can't push to GitHub. In the ChatGPT desktop app's Codex mode, internet access is off until you approve it, which `gh` needs, and it reads `AGENTS.md` rather than `CLAUDE.md`.

## More

[Getting started with Claude Code](https://paulgp.substack.com/p/getting-started-with-claude-code) ·
[Large datasets and structured databases](https://paulgp.substack.com/p/large-datasets-and-structured-databases) ·
[Integration and collaboration](https://paulgp.substack.com/p/integration-and-collaboration-in) ·
[Software Carpentry: git](https://swcarpentry.github.io/git-novice/)
