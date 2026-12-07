# Backend skill sources

Imported 2026-12-07. Each skill folder retains its upstream name and files. Review source and project compatibility before use. These are not security certifications.

| Skill | Source | Upstream commit |
| --- | --- | --- |
| sql-optimization | https://github.com/github/awesome-copilot/tree/main/skills/sql-optimization | 8d5f0a6ce22af2bf95525d1a547fc59793f5cf9e |
| security-review | https://github.com/github/awesome-copilot/tree/main/skills/security-review | 8d5f0a6ce22af2bf95525d1a547fc59793f5cf9e |
| java-springboot | https://github.com/github/awesome-copilot/tree/main/skills/java-springboot | 8d5f0a6ce22af2bf95525d1a547fc59793f5cf9e |
| api-design-principles | https://github.com/wshobson/agents/tree/main/plugins/backend-development/skills/api-design-principles | e66c24f24d475dff3d34cc3042038b4003ced44e |
| architecture-patterns | https://github.com/wshobson/agents/tree/main/plugins/backend-development/skills/architecture-patterns | e66c24f24d475dff3d34cc3042038b4003ced44e |
| dotnet-webapi | https://github.com/dotnet/skills/tree/main/plugins/dotnet-aspnetcore/skills/dotnet-webapi | 1f140e794226d096eef7096b87bb28b4269da9a1 |
| fastapi | https://github.com/fastapi/fastapi/tree/master/fastapi/.agents/skills/fastapi | 0124309edd2a59c8413716739e267c4f4e6e2d14 |
| golang-database | https://github.com/samber/cc-skills-golang/tree/main/skills/golang-database | 545e9d9aaf00df6a5ac8ff6c7bb3f977a6621bb3f |

Notes: SQL examples must be adapted to the target database and checked for equivalent results. Security-review does not list C# as a supported language. The API example uses wildcard CORS and trusted hosts and is not a production configuration. golang-database favors SQL and disallows ORMs; existing project and user requirements take precedence. The selected polyglot-test-agent was not found at the original source path and was not imported.
