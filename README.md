# Skills

Mis skills personales para agentes de código (formato estándar `SKILL.md`).

## Skills

| Skill | Para qué |
|-------|----------|
| [db-query-optimization](skills/db-query-optimization/SKILL.md) | Diagnosticar y arreglar queries SQL lentas: planes de ejecución, índices, anti-patrones, paginación (PostgreSQL, MySQL, SQL Server) |
| [db-transactions-acid](skills/db-transactions-acid/SKILL.md) | Transacciones correctas: límites, condiciones de carrera, bloqueos, niveles de aislamiento y reintentos |
| [db-schema-design](skills/db-schema-design/SKILL.md) | Diseño de esquemas: claves, constraints, tipos, normalización (1NF–BCNF), denormalización, patrones (árboles, polimorfismo, multi-tenant, soft delete) y migraciones |

## Estructura

```
skills/
└── <nombre-skill>/
    ├── SKILL.md        # frontmatter (name, description) + reglas clave, corto
    └── references/     # detalle extenso, el agente lo lee solo si lo necesita
```

## Instalar

**Claude Code** (como plugin):

```
/plugin marketplace add paugarcia32/skills
/plugin install personal-skills@personal-skills
```

**Cualquier agente** (Claude Code, Codex, Cursor...):

```
npx skills add paugarcia32/skills
```

**Manual:** clona el repo y copia o enlaza `skills/<nombre>` en `~/.claude/skills/`.
