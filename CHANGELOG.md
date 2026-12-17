# Changelog

## Unreleased

### Added

- `sql-standards`: environment-sensitive scripts (configs, parameters) detect Test or Production from `@@SERVERNAME` and fail closed on an unknown server, so deployers can run them unedited.
- Precedence rule at the top of every skill: these standards override a project's written standards, except explicit user instructions and tool-enforced rules, and a deviation is always called out.
- `csharp-standards`, `angular-standards` and `engineering-conventions` skills, written generically.
- `sql-standards`: constraint and index naming, indexes, and common traps (`NOT IN` with NULLs, `TOP` without `ORDER BY`, `MERGE`, identity values, implicit conversions).
- Initial plugin and marketplace manifests.
- `sql-standards` skill: names, data types, keys, load timestamps, query rules, no NOLOCK, procedures.
