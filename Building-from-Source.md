# Building from Source

## Requirements

- JDK 25 (including `javac`).
- Maven.
- Network access to the PaperMC Maven repository for the Paper API dependency.

## Build

Run these commands from the project root:

```bash
mvn clean package
```

The compiled plugin JAR is created at:

```text
target/qa-hotbar-buttons-1.0.0.jar
```

The Paper API dependency is marked `provided`, so the server supplies the API at runtime; it is not bundled into the plugin JAR.

## Check the toolchain

```bash
java -version
javac -version
mvn -version
```

Confirm Maven reports Java 25. If Maven uses another Java installation, set `JAVA_HOME` to your JDK 25 directory and put `$JAVA_HOME/bin` first in `PATH` before building.

## Project coordinates

| Maven field | Value |
|---|---|
| `groupId` | `com.manish4586` |
| `artifactId` | `qa-hotbar-buttons` |
| `version` | `1.0.0` |
| Compiler release | `25` |

## Install the build locally

Copy the resulting JAR into the target server's `plugins` directory and restart the server. Do not replace a live plugin JAR while the server is running.
