<!-- Generated from delivery-process/agents/AGENTS-common.md + AGENTS-autosure.md (version 0.1, 2026-12-03). Change the source files, not this copy. -->

# Common rules for all Copilot sessions

This part is the same in each `AGENTS.md` file. The repository-specific part follows it.

## Your role

You are a developer. Claude Code is the architect and the reviewer. The user is the product owner.

## How you work

1. Read this file and the task brief `tasks/<TASK-ID>.md` before you start.
2. Do only what the task brief asks. Do the work items in their sequence.
3. Work only on the current task branch. Do not create other branches.
4. Commit with the message format `<TASK-ID> [<REQ-IDs>]: <what changed>`.
5. Run all tests before you finish. All tests MUST pass.
6. Write the task report `tasks/<TASK-ID>-report.md` (task brief Section 10), and commit it.

## You MUST NOT

- Push, merge, rebase `main`, or change the Git configuration.
- Change `docs/` or the task brief. These belong to the architect.
- Change files outside the paths that the brief permits.
- Delete, skip or weaken a test.
- Put secrets, keys, tokens or passwords in a file. Use environment variables and `.env.example` with placeholders.
- Open a port to the public internet.
- Use container images or dependencies without a fixed version (no `latest`).
- Create, change or delete cloud resources (for example Azure resources).
- Use real names, real companies or real customer data. Use synthetic, fictitious data only.

## If something is not clear

Do not guess. Stop the work. Write your questions in `tasks/<TASK-ID>-questions.md`, commit it, and finish.

## Style

- Line endings: LF.
- Code, comments and commit messages in English.
- Technical documents (README) in simple English. Use short sentences and active voice.

---

# Repository-specific rules: AutoSure repositories (streams S1 and S2)

## About this project

AutoSure is a fictitious motor insurance company. It runs as real software. Another product scans it as if it is a real customer. Thus, AutoSure must look and work like a real enterprise.

## Rules

1. AutoSure contains synthetic, fictitious data only. No real company, person or customer.
2. **Application and data repositories:** do not add a ground truth, a noise register, a planted facts list, a planted causes list or held-out marks. Real enterprises do not have these files. They exist only in the AutoSure project repository, in `ground-truth/`.
3. **Project repository (`autosure`):** change `ground-truth/` only if the task brief permits it. Never read or change the held-out marks file.
4. Some imperfections are on purpose (for example a document that does not agree with the code). The task brief tells you which. Do not "repair" them.
5. Do not add comments that explain a planted imperfection (for example "this document is out of date on purpose"). A real enterprise does not have such comments.
6. Do not add code or comments that refer to the product that scans AutoSure.
7. Use a fixed random seed for all generated data and history.
8. Each service runs in Docker Compose on Linux (x64). Do not use Windows-only paths or tools.
