# Contributing

Contributions are welcome through the project's GitHub repository.

## Before opening a change

- Check existing issues and pull requests for related work.
- Keep changes focused and explain the user-visible behaviour they alter.
- Do not add configuration options, commands, permissions, or compatibility claims unless they are implemented and documented.
- Test against the server software and version you claim to support.

## Build and test

Build with JDK 25 and Maven:

```bash
mvn clean package
```

For runtime changes, test on a disposable Paper/Purpur test server with the relevant QualityArmory version. Include the server version and test results in the pull request.

## Pull request checklist

- [ ] The change has a clear description and rationale.
- [ ] The project builds successfully with Java 25.
- [ ] Runtime behaviour has been tested where applicable.
- [ ] Documentation reflects the implemented behaviour.
- [ ] No credentials, tokens, or private server data are included.
