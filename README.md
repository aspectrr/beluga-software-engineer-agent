# beluga-software-engineer-agent

Software engineering agent for [Beluga](https://github.com/aspectrr/beluga). Issue-driven development — triages Linear issues, writes code, opens PRs via GitHub.

## Install

```bash
beluga agent install https://github.com/aspectrr/beluga-software-engineer-agent
```

This auto-installs all required extensions and their dependencies.

## Extensions

| Extension | Why | Source |
|---|---|---|
| **linear** | Triage issues, update status, comment, search, assign | [beluga-ext-linear](https://github.com/aspectrr/beluga-ext-linear) |
| **github** | Push code, create/update/list PRs, comment on PRs | [beluga-ext-github](https://github.com/aspectrr/beluga-ext-github) |

### Manual install (if auto-install skipped)

```bash
beluga extend install https://github.com/aspectrr/beluga-ext-linear
beluga extend install https://github.com/aspectrr/beluga-ext-github
```

## Configure

After installing, add routing to `.beluga/config.json`:

```json
{
  "routing": {
    "linear:default": "software-engineer",
    "github:default": "software-engineer",
    "_default": "default"
  }
}
```

Then configure extension credentials in `beluga.yaml`:

```yaml
extensions:
  linear:
    api_key: "lin_api_xxx..."
    team_id: "your-team-id"
  github:
    app_id: 12345
    private_key_path: /path/to/key.pem
```

Restart Beluga.

## Customize

Edit `SYSTEM.md` in `.beluga/agents/software-engineer/` to change the agent's behavior and personality.
