# CLAUDE.md

Monorepo with two independent sub-projects. Before working on one, read its own notes: `aural-solfege-service/CLAUDE.md` or `auth-server/README.md`.

- `aural-solfege-service/`: Spring Boot main service (JDK 25). Build and architecture notes in its own `CLAUDE.md`.
- `auth-server/`: Keycloak (Docker, realm import in `realm/`). No build step.
- Root `pom.xml` (`aural-solfege-parent`) is the Maven parent + aggregator: shared Spring Boot parent, Java version and JDK enforcer. Run Maven from the root (`mvn test`, `mvn -pl aural-solfege-service spring-boot:run`) or from inside the service folder.
- Root `docker-compose.yml` `include`s both sub-projects' compose files (service DB on :5432, Keycloak on :8081).

## Workflow

If the superpowers plugin is active, use its full process (brainstorming, approved design doc, written plan, test-first) for new features and larger changes. For questions, small fixes, docs and config edits, work directly and load a skill only when it clearly helps. Use subagents for implementation only when the work splits into sizeable independent pieces.
