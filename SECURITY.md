# Security policy

This policy applies to every repository of the organization that has no `SECURITY.md` of its own.

## Report a vulnerability

Open the **Security** tab of the affected repository and choose **Report a vulnerability**. The report
is private: only you and the maintainer can read it. Please do not open a public issue.

Say which version or commit, what an attacker can do, and the steps that show it. Use invented data,
never a real conversation, note or token.

One person maintains these projects, so there is no guaranteed response time. You will get the answer
in the report, and credit in the advisory if you want it.

## Supported versions

Fixes go to the latest release. A repository without releases is fixed on `main`. Older versions get
no separate fixes.

## What matters most

These tools read private material and let an agent act on it. Reports about these are the most useful:

- a secret that redaction should have removed and that reaches an archive, an index, a log or a commit;
- text from a web page, a note or a conversation that makes a tool run a command or write outside its
  data directory;
- private data sent to a service that the configuration does not name;
- a server or extension that answers someone who should have no access.

Redaction works with patterns, so a secret in an unknown format can pass. That is a known limit, and a
missed format is still worth a report.
