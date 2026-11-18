# Compatibility

## Verified build target from project metadata

The Maven project declares `io.papermc.paper:paper-api` with the version range `[26.3.build,)` and compiles with Java release 25. The plugin descriptor declares `api-version: '26.3'`.

The project's documented target is Paper/Purpur 26.3.

## Server software status

| Server software | Status based on current project metadata |
|---|---|
| Paper 26.3 | Intended target; test on the exact server build before production use |
| Purpur 26.3 | Intended target; Purpur is the user's target server, but each build should be tested |
| Spigot | Not established; the project compiles against Paper API, not Spigot API |
| Bukkit implementations generally | Not established as a separate compatibility target |

Do not advertise Spigot or all Bukkit implementations as supported until the plugin is built and tested against those platforms.

## Dependencies

`plugin.yml` declares `QualityArmory` as a soft dependency. The plugin calls `/qa shop` and `/qa craft` through the server command dispatcher. The exact commands and permission nodes must exist in the installed QualityArmory version.

## Java

The Maven compiler release is 25. Build and run with a compatible Java 25 installation unless the platform's documented runtime requirements change.
