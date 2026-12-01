# AGENTS.md

This Mule extension renders Apache Velocity templates from strings and substitution values.

## Build and verification

- Run `./mvnw verify` with Java 8 to mirror `Build-Maven` in `.github/workflows/build.yml`. CI enables the Mule EE Maven repository.
- `src/test/java/com/avioconsulting/mule/velocity/MuleVelocityModuleOperationsTestCase.java` and `src/test/resources/test-mule-config.xml` exercise the processor in Mule. Use them for render behavior and check `Build-Maven` on the PR.

## Consumer contract

- `src/main/java/com/avioconsulting/mule/velocity/internal/MuleVelocityModuleOperations.java` exposes the Process Template operation; `src/main/java/com/avioconsulting/mule/velocity/api/processor/` contains its input types.
- Preserve the string template, substitution map, log tag, and rendered output contract. Ask before changing coercion, escaping, or error behavior and update `README.md` for intentional behavior changes.

## AI issue triage and fixes

- Use `bug` for incorrect rendering, `enhancement` for new capabilities, and `question` for usage. Use `need information` for incomplete reports and `ai-triaged` once classified, where available.
- Ask for module, Mule runtime, and Java versions; a small synthetic template; substitution keys and value types; and expected versus actual rendered text or a redacted exception. Mention the documented hyphenated-variable limitation when relevant.
- Do not request customer templates, message data, or secrets. Verify a fix against representative fixture output, preserving literal text and whitespace where callers rely on it.
