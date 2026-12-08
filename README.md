# Skills

My personal skills for coding agents (standard `SKILL.md` format).

## Skills

| Skill | What it's for |
|-------|---------------|
| [db-query-optimization](skills/db-query-optimization/SKILL.md) | Diagnose and fix slow SQL queries: execution plans, indexes, anti-patterns, pagination (PostgreSQL, MySQL, SQL Server) |
| [db-transactions-acid](skills/db-transactions-acid/SKILL.md) | Correct transactions: boundaries, race conditions, locking, isolation levels and retries |
| [db-schema-design](skills/db-schema-design/SKILL.md) | Schema design: keys, constraints, types, normalization (1NF–BCNF), denormalization, patterns (trees, polymorphism, multi-tenancy, soft delete) and migrations |

## Structure

```
skills/
└── <skill-name>/
    ├── SKILL.md        # frontmatter (name, description) + key rules, kept short
    └── references/     # in-depth detail, read by the agent only when needed
```

## Install

**Claude Code** (as a plugin):

```
/plugin marketplace add paugarcia32/skills
/plugin install personal-skills@personal-skills
```

**Any agent** (Claude Code, Codex, Cursor...):

```
npx skills add paugarcia32/skills
```

**Manual:** clone the repo and copy or symlink `skills/<name>` into `~/.claude/skills/`.
