# Troubleshooting

## Buttons do not appear

1. Confirm QAHotbarButtons is present in the server's `plugins` directory.
2. Check the startup log for `QAHotbarButtons enabled`.
3. Join the server, or run `/qahotbar refresh` as an operator (or a user with `qahotbar.admin`).
4. Check whether slots 1 and 9 are occupied and whether the inventory has an empty slot. The plugin preserves existing items and asks for inventory space if it cannot safely move an item.

## Right-click does not open the Shop or Craft menu

- Confirm QualityArmory is installed and enabled.
- Confirm the installed QualityArmory version provides `/qa shop` and `/qa craft`.
- Check that the player has `qualityarmory.shop` or `qualityarmory.craft`, as appropriate.
- Review the server console for command or plugin errors.

QAHotbarButtons dispatches the commands as the player, not as console.

## `/qahotbar refresh` says permission denied

The command requires `qahotbar.admin`. The plugin descriptor sets this permission's default to operators.

## Build fails

- Check `java -version`, `javac -version`, and `mvn -version`.
- The project requires a Java 25 compiler and Maven.
- Confirm Maven is actually running under Java 25; a Java 17 Maven runtime cannot compile with `--release 25`.
- Review the first Maven error above `BUILD FAILURE`; later errors may be consequences of the first one.

## What to include in a bug report

Include the QAHotbarButtons version, server software and exact build, Java version, QualityArmory version, relevant log excerpt, and reproduction steps. Remove tokens, passwords, IPs you do not wish to disclose, and other sensitive information before posting logs.
