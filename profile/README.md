<p align="center"><img src="https://raw.githubusercontent.com/syntopica/.github/main/profile/images/banner.png" width="100%" alt="Syntopica: open source tools for people who work with coding agents"></p>

**Open source tools for people who work with coding agents such as Claude Code, Codex and Cursor.** They fix three things that go wrong when an agent works on a project for more than a day: it loses the work it finds, it lets the code drift, and it forgets what was decided last week.

## Start with one of these

Each one works alone, installs with one command and needs no account.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/syntopica/tadu"><img src="https://raw.githubusercontent.com/syntopica/tadu/main/docs/images/social-preview.png" alt="tadu: the task backlog that coding agents and people share, in Git"></a>

**[tadu](https://github.com/syntopica/tadu)** keeps the bugs and follow-up work your agent finds in a backlog inside your repository. The next session, another agent or you picks them up. A CLI, an MCP server and a local kanban board.

```bash
uv tool install tadu
```

</td>
<td width="50%" valign="top">
<a href="https://github.com/syntopica/codeality"><img src="https://raw.githubusercontent.com/syntopica/codeality/main/docs/assets/social-preview.png" alt="codeality: code quality checks that tell you which project rule failed and what to fix"></a>

**[codeality](https://github.com/syntopica/codeality)** checks the code your agent writes against the rules of your project, and each failure says what to fix. ESLint, Prettier, TypeScript, Python, Go and more.

```bash
pnpm dlx @syntopica/codeality doctor
```

</td>
</tr>
</table>

## Give your agent a memory

The rest of the tools form one system: your agent finds past decisions instead of repeating the investigation, and keeps a wiki that you own as plain Markdown files.

<p align="center"><img src="https://raw.githubusercontent.com/syntopica/syntopica/main/docs/images/how-it-works.png" width="100%" alt="How the memory works: capture, recall, write, maintain"></p>

**To set it up, give [syntopica/syntopica](https://github.com/syntopica/syntopica) to your agent.** Its `AGENTS.md` walks the agent through choosing the parts, installing them and checking each one.

<table>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/syntopica/syntopica"><img src="https://raw.githubusercontent.com/syntopica/syntopica/main/docs/images/social-preview.png" alt=""></a>

**[syntopica](https://github.com/syntopica/syntopica)** The setup guide for the whole system. Give it to your agent.

<sub>Start here for the full setup</sub>

</td>
<td width="33%" valign="top">
<a href="https://github.com/syntopica/scribe"><img src="https://raw.githubusercontent.com/syntopica/scribe/main/docs/images/social-preview.png" alt=""></a>

**[scribe](https://github.com/syntopica/scribe)** Copies the conversations of your coding agents into one redacted archive. It only reads the originals.

<sub>Works alone</sub>

</td>
<td width="33%" valign="top">
<a href="https://github.com/syntopica/atrium"><img src="https://raw.githubusercontent.com/syntopica/atrium/main/docs/images/social-preview.png" alt=""></a>

**[atrium](https://github.com/syntopica/atrium)** Searches past conversations and Markdown notes, from the command line or over MCP, and cites the source.

<sub>Works alone</sub>

</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/syntopica/brain"><img src="https://raw.githubusercontent.com/syntopica/brain/main/docs/images/social-preview.png" alt=""></a>

**[brain](https://github.com/syntopica/brain)** A wiki in Markdown that your agent maintains and you own, with an index, a link graph and checks.

<sub>Works alone</sub>

</td>
<td width="33%" valign="top">
<a href="https://github.com/syntopica/clips"><img src="https://raw.githubusercontent.com/syntopica/clips/main/docs/images/social-preview.png" alt=""></a>

**[clips](https://github.com/syntopica/clips)** Turns saved articles and newsletters into wiki pages that cite their source. You approve each change.

<sub>Needs brain</sub>

</td>
<td width="33%" valign="top">
<a href="https://github.com/syntopica/clipper"><img src="https://raw.githubusercontent.com/syntopica/clipper/main/docs/images/social-preview.png" alt=""></a>

**[clipper](https://github.com/syntopica/clipper)** A Chrome extension that saves a web page as Markdown to a private GitHub repository of yours.

<sub>Works alone</sub>

</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/syntopica/capture"><img src="https://raw.githubusercontent.com/syntopica/capture/main/docs/images/social-preview.png" alt=""></a>

**[capture](https://github.com/syntopica/capture)** A small self-hosted inbox for links you share from your phone.

<sub>Works alone, with MySQL</sub>

</td>
<td width="33%" valign="top">
<a href="https://github.com/syntopica/agents"><img src="https://raw.githubusercontent.com/syntopica/agents/main/docs/images/social-preview.png" alt=""></a>

**[agents](https://github.com/syntopica/agents)** One source of rules, skills and hooks for several coding agents.

<sub>Works alone</sub>

</td>
<td width="33%" valign="top">
<a href="https://github.com/syntopica/worker"><img src="https://raw.githubusercontent.com/syntopica/worker/main/docs/images/social-preview.png" alt=""></a>

**[worker](https://github.com/syntopica/worker)** Runs background AI jobs on your own machines first, with privacy rules for each job.

<sub>Works alone</sub>

</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/syntopica/orbit"><img src="https://raw.githubusercontent.com/syntopica/orbit/main/docs/images/social-preview.png" alt=""></a>

**[orbit](https://github.com/syntopica/orbit)** A control panel for macOS: what each part is doing, what failed and what waits for you.

<sub>Needs a Syntopica setup</sub>

</td>
<td width="33%" valign="top">
<a href="https://github.com/syntopica/memory-bench"><img src="https://raw.githubusercontent.com/syntopica/memory-bench/main/docs/images/social-preview.png" alt=""></a>

**[memory-bench](https://github.com/syntopica/memory-bench)** A benchmark for agent memory in Spanish and English. Early: it measures whether search finds the source.

<sub>Works alone</sub>

</td>
<td width="33%" valign="top">
<a href="https://github.com/syntopica/test-data"><img src="https://raw.githubusercontent.com/syntopica/test-data/main/docs/images/social-preview.png" alt=""></a>

**[test-data](https://github.com/syntopica/test-data)** Synthetic sample data, so you can report a bug without sharing your notes.

<sub>For testing</sub>

</td>
</tr>
</table>

## Why you can check it instead of trusting it

- **Your data stays in your files.** The engines are public. Your notes, conversations and configuration live in a separate directory of yours, and no engine repository holds them.
- **The packages say where they come from.** The tadu and codeality packages on PyPI and npm are built by GitHub Actions and carry a signed provenance record that links them to the source commit.
- **The limits are written down.** The README of each memory tool has a "Status and limits" section that says what it does not do.
- **MIT license**, tests that you can read and run, and a [private form](https://github.com/syntopica/.github/blob/main/SECURITY.md) for security problems.

One person maintains these projects. That is also a risk you should know: there is no company and no support contract behind them. The files are plain Markdown and JSON, so you keep your data if you stop using the tools.

[Contributing](https://github.com/syntopica/.github/blob/main/CONTRIBUTING.md) · [Security](https://github.com/syntopica/.github/blob/main/SECURITY.md) · [Code of conduct](https://github.com/syntopica/.github/blob/main/CODE_OF_CONDUCT.md) · [Synthetic test data](https://github.com/syntopica/test-data) · [Logos](https://github.com/syntopica/brand)
