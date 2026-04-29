# dyia-smoke-test-plugin

Throwaway marketplace + plugin used to validate that Cowork desktop's plugin system supports the patterns we plan to use for the real `dyia-second-brain` plugin.

**Not for production.** Delete after smoke test passes.

## Tests this validates

- `/plugin marketplace add` from a local path
- `/plugin install <plugin>@<marketplace>`
- Plugin manifest with `userConfig` prompts user on enable
- `${user_config.vault_path}` substitutes into `.mcp.json`
- Filesystem MCP server bundled with the plugin
- Skill auto-discovery from `skills/`
- Skill namespacing (`/test-plugin:echo-write`)
- `$ARGUMENTS` substitution
- CLAUDE.md auto-load from a path-scoped vault
- Whether monitors (`monitors/monitors.json`) are honored by Cowork desktop's plugin system

## Local install for testing

```
/plugin marketplace add ~/dev/dyia-smoke-test-plugin
/plugin install test-plugin@skisken-smoke-test
```

When prompted for `vault_path`, paste the absolute path to `~/dev/smoke-test-vault/`.

## Invocation

After install, run from chat:

```
/test-plugin:echo-write smoke-001
```

Or test natural-language auto-invocation:

```
run the smoke test
```

The skill reports back PASS/FAIL for each platform capability.
