---
tags: [AI]
---

## Using available Claude settings

Global settings (applying to all directories) can be set in
`.claude/settings.json`.

Good settings:

```json
{
  "permissions": {
    "deny": [
      "Bash(rm -rf:*)",
      "Bash(git push:*)",
      "Bash(sudo:*)",
      "Bash(curl:*)",
      "Read(./.env)",
      "Read(~/.ssh/**)"
    ],
    "allow": [
      "Bash(npm run test:*)",
      "Bash(npm run lint:*)",
      "Bash(git status)",
      "Bash(git diff:*)"
    ]
  }
}
```

**General good practice would also be to commit and stash before a session. Use
`git diff` before committing and `git restore` if unhappy.**

### Claude sandbox

Claude can run in sandbox mode with `/sandbox`. At a project level you could
then limit its network access e.g:

```json
{
  "sandbox": {
    "enabled": true,
    "network": {
      "allowedDomains": ["registry.npmjs.org", "github.com", "*.github.com"]
    },
    "credentials": {
      "files": [
        { "path": "~/.ssh", "mode": "deny" },
        { "path": "~/.aws/credentials", "mode": "deny" }
      ]
    },
    "excludedCommands": ["docker compose *"]
  },
  "permissions": {
    "deny": ["Read(~/.ssh/**)", "Read(./.env)"]
  }
}
```

## Docker sandbox

The safeguards and sandboxing offered by Claude itself is limited to its shell
commands and Claude is still operative on your machine, albeit with certain CLI
limitations.

A more heavyweight solution is to put Claude itself in an isolated container
separate from your actual machine. With this in place, Claude only has access to
local resources that you mount in (specified in the
[Dockerfile](./Docker_compose_and_Dockerfile_difference.md)).

This is provided by [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/).
This also has an app that allows you to monitor what is happening from the
outside; the network requests and file access etc.
