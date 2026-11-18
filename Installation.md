# Installation

## Requirements

The project source targets:

- Java 25 at runtime/build time.
- Paper API 26.3 build line.
- A Paper/Purpur server on the corresponding 26.3 API line.
- QualityArmory installed separately for the `/qa shop` and `/qa craft` commands.

The source declares QualityArmory as a soft dependency. QAHotbarButtons can therefore load without it, but its menu buttons will not work unless the relevant QualityArmory commands are available.

## Install a release JAR

1. Download the QAHotbarButtons JAR from the project's release page.
2. Place the JAR in the server's `plugins` directory, alongside the QualityArmory plugin JAR.
3. Start or restart the server.
4. Check the server startup log for the `QAHotbarButtons enabled` message.
5. Join the server. The plugin places the buttons when a player joins.

Do not put the source ZIP or the Maven project folder in `plugins`; the server needs the compiled `.jar` file.

## Build from source

See [[Building-from-Source]] for the Maven build instructions.

## QualityArmory permissions

The buttons dispatch commands as the player, so the player must have the QualityArmory permissions checked by the plugin:

- `qualityarmory.shop`
- `qualityarmory.craft`

The source README gives these LuckPerms examples for the default group:

```text
/lp group default permission set qualityarmory.shop true
/lp group default permission set qualityarmory.craft true
```

Only grant permissions to groups or users who should be allowed to use those QualityArmory features. Permission availability and command behaviour ultimately depend on the installed QualityArmory version.
