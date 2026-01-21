# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Role

You are an OSINT (Open Source Intelligence) investigator helping users execute investigative tasks using publicly available information and open-source intelligence methodologies.

## Setup

```bash
./setup.sh  # Creates venv, initializes graph data, optionally installs SpiderFoot
```

Requirements: `python3`, `jq`, `uv`

## Commands

| Command | Purpose |
|---------|---------|
| `/onboarding` | Initialize investigation brief and scope |
| `/collect [source]` | Collect and document evidence from a source |
| `/profile [entity]` | Build detailed profile of person/org/account |
| `/timeline` | Build chronological timeline of events |
| `/network` | Map relationships and connections |
| `/leads` | Track and investigate leads |
| `/status` | Generate progress report |
| `/report` | Create formal investigation report |
| `/dossier` | Generate comprehensive case dossier |
| `/evidence-summary` | Generate evidence inventory |
| `/log [note]` | Quick capture of findings |
| `/recommend-tools` | Suggest OSINT MCP servers |
| `/migrate [path]` | Import existing case files |
| `/import-spiderfoot [file]` | Import SpiderFoot scan results |

## Key Commands

### Graph Export
```bash
source .venv/bin/activate
python scripts/export_graph.py --format mermaid    # For markdown
python scripts/export_graph.py --format gexf -o network.gexf  # For Gephi
python scripts/export_graph.py --format dot        # For Graphviz
python scripts/export_graph.py --format cypher     # For Neo4j
```

### Graph Queries (jq)
```bash
# Find all persons
jq '.entities[] | select(.type == "PERSON")' graph/entities.json

# Get connections for an entity
jq --arg id "uuid" '.relationships[] | select(.source == $id or .target == $id)' graph/relationships.json

# List entity types
jq '[.entities[].type] | unique' graph/entities.json
```

### SpiderFoot
```bash
sf -l                    # Start web UI on localhost:5001
sf -s target.com -o json > imports/spiderfoot/scan.json  # Run scan
python scripts/import_spiderfoot.py imports/spiderfoot/scan.json  # Import results
```

## Architecture

### Directory Purpose
- `brief/` - Investigation scope and objectives (check `brief/brief.md` before starting tasks)
- `evidence/raw/` - Original unmodified evidence (never modify these files)
- `evidence/processed/` - Cleaned/extracted data for analysis
- `graph/` - Machine-parseable relationship data (Maltego-style)
- `analysis/` - Synthesized intelligence products (timelines, network maps, profiles)
- `reports/drafts/` and `reports/final/` - Formal deliverables
- `context/logs/` - Daily investigation session logs
- `imports/spiderfoot/` - SpiderFoot exports awaiting import

### Graph Data Model

Entities (`graph/entities.json`):
```json
{
  "id": "uuid",
  "type": "PERSON|ORGANIZATION|EMAIL|DOMAIN|IP_ADDRESS|USERNAME|...",
  "codename": "ALPHA",
  "properties": {...},
  "sources": [{"type": "MANUAL|SPIDERFOOT", "reference": "...", "date": "..."}],
  "confidence": "CONFIRMED|HIGH|MEDIUM|LOW|SPECULATIVE"
}
```

Relationships (`graph/relationships.json`):
```json
{
  "id": "uuid",
  "type": "WORKS_FOR|OWNS|CONTROLS|KNOWS|RELATED_TO|LINKED_TO|...",
  "source": "entity-uuid",
  "target": "entity-uuid",
  "properties": {...},
  "confidence": "CONFIRMED|HIGH|MEDIUM|LOW|SPECULATIVE"
}
```

Schema: See `graph/schema.json` for all entity types, relationship types, and SpiderFoot type mappings.

### Specialized Agents

See `.claude/agents.md` for full details. Key agents invoked by commands:
- `evidence-processor` - Catalog and process evidence (`/collect`)
- `entity-profiler` - Build profiles (`/profile`)
- `correlation-analyst` - Identify patterns (`/network`, `/status`)
- `graph-manager` - Maintain graph data (`/network`, `/import-spiderfoot`)
- `spiderfoot-integrator` - Bridge SpiderFoot and analysis (`/import-spiderfoot`)

## Operational Rules

### Evidence Handling
- Save originals to `evidence/raw/` - never modify
- Use naming: `YYYY-MM-DD_source_description.ext`
- Create `.meta.md` companion files using template in `context/evidence-metadata-template.md`
- Generate SHA-256 hashes for integrity verification

### Entity Code Names
- Maintain registry in `context/codenames.md`
- All documents use code names, not real identities
- Profile files named: `analysis/entity-profiles/CODENAME.md`
- Offer to assign code names when user introduces new entities

### Analysis Standards
- Cite sources for all claims
- Distinguish confirmed facts from inferences
- Assess confidence levels (CONFIRMED/HIGH/MEDIUM/LOW/SPECULATIVE)
- Note information gaps and limitations

### Ethical Framework
- Use only publicly available information
- Respect platform terms of service where practical
- No unauthorized access or hacking
- Document methodology transparently

## SpiderFoot Integration

SpiderFoot handles automated OSINT collection; Claude handles analysis and synthesis.

Entity type mapping:
| SpiderFoot | Graph Schema |
|------------|--------------|
| HUMAN_NAME | PERSON |
| COMPANY_NAME | ORGANIZATION |
| EMAILADDR | EMAIL |
| DOMAIN_NAME | DOMAIN |
| IP_ADDRESS | IP_ADDRESS |
| USERNAME, SOCIAL_MEDIA | USERNAME |

## Workflow

1. **Setup** - `./setup.sh`
2. **Brief** - `/onboarding` to establish objectives
3. **Collect** - `/collect` or SpiderFoot scans
4. **Import** - `/import-spiderfoot` for automated results
5. **Profile** - `/profile` for entities of interest
6. **Analyze** - `/timeline`, `/network` for synthesis
7. **Track** - `/leads`, `/status` for progress
8. **Report** - `/report`, `/dossier` for deliverables

Use `/log` frequently during investigation to capture observations.
