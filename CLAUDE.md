# k8s-otus-airflow: project guide for Claude

What is here and how it works: [`README.md`](README.md).

## Ownership

This is a **personal project**, it belongs to no employer. Work on it only as the owner's
personal GitHub account, **JeroniMan**: commits, pushes, PRs and merges.

Rules for a session:

- Before the first commit or push check `git config user.email` and
  `gh api user --jq .login`. If the login is not `JeroniMan`, or the email is a work one,
  stop and ask; do not switch accounts yourself.
- Do not use connectors, MCP servers or credentials of a work account here, and do not
  publish anything from this project through one.
- Which Claude subscription pays for the session does not matter. Nothing else from that
  account comes into this project, and nothing from this project goes there.
- Never write an employer's name here, nor its products, domains or work accounts: not in files,
  commit messages, branch names or PR texts. Say "work" or "the employer". If you find one,
  remove it and tell the owner.
