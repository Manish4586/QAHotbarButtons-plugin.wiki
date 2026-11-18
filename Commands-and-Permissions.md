# Commands and Permissions

## Command

| Command | Description | Access |
|---|---|---|
| `/qahotbar refresh` | Re-applies the Shop and Craft buttons to all online players | `qahotbar.admin` |

The command is declared in `plugin.yml` as `/qahotbar`. The implementation accepts the single argument `refresh`.

## Permissions

| Permission | Purpose | Default |
|---|---|---|
| `qahotbar.admin` | Allows use of `/qahotbar refresh` | Operator (`op`) |
| `qualityarmory.shop` | Checked before dispatching `/qa shop` | Defined by QualityArmory/server permissions |
| `qualityarmory.craft` | Checked before dispatching `/qa craft` | Defined by QualityArmory/server permissions |

The two `qualityarmory.*` permissions are not registered by QAHotbarButtons; they are checked by this plugin and must be provided by the installed QualityArmory setup or permission manager.

## LuckPerms examples

To grant the QualityArmory permissions to the default group:

```text
/lp group default permission set qualityarmory.shop true
/lp group default permission set qualityarmory.craft true
```

To grant refresh access to a trusted group, use your permission manager to grant `qahotbar.admin` to that group. The plugin declares this permission as operator-only by default.
