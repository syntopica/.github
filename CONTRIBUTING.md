# Contributing to Syntopica

Bug reports, questions and pull requests are welcome in every repository of the organization. This
guide applies to each one that has no `CONTRIBUTING.md` of its own.

## Report a bug or ask a question

Open an issue in the repository of the tool, not here. Include the command you ran, its whole output,
the version or commit, and your operating system. A bug that someone else can reproduce from an empty
directory gets fixed first.

A security problem goes through the [private form](SECURITY.md), never through an issue.

These tools read private material: conversations, notes, saved pages, tokens. Replace names, paths,
hosts and keys with invented ones before you paste anything. Every issue is public.

## Change something

1. For anything larger than a fix, open an issue first and say what you want to do. It saves you from
   writing something that will not be merged.
2. Read the `README.md` and, where it exists, the `AGENTS.md` of the repository. They name the setup
   and the checks. The workflow in `.github/workflows/` runs the same checks on your pull request.
3. Add a test for a behavior you change, and update the documentation in the same pull request.
4. Keep one purpose per pull request.

What every repository asks for:

- **Invented data only.** The engines are public and the data they work on is private. No real
  conversation, note, name, host or account in code, tests, fixtures or examples.
- **English** in code, comments, documentation and commit messages.
- **Commit messages** in the form of [Conventional Commits](https://www.conventionalcommits.org), such
  as `fix: keep the date of a page with no title`.

Changes written with a coding agent are fine. Read the result yourself before you send it: you answer
for it in the review.

## What to expect

One person maintains these projects. An answer can take some days. If a pull request does not fit, you
will get the reason.

By taking part you accept the [code of conduct](CODE_OF_CONDUCT.md). Your contribution is published
under the license of the repository, which is MIT.
