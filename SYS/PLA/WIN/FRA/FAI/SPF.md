---
rfc: FAI
apc:
aoc:
otc: SPF
labels:
  - Framework AI
---

# Strings, Patterns & Flows

## Tiers

- **000STR** — string: `{app}-{object}-{type}` - apc-aoc-otc
- **000PAT** — pattern: strings joined
- **000FLO** — flow: patterns joined

---

## 000CLA – Claude

---

### Session

**String**
`llm-agt-ses`

**Pattern**
`llm-agt-ses → dol-tic-crt`

**Flow**
`llm-agt-ses → dol-tic-crt → dol-tic-end`

---

### Vault Documentation

**Strings**
`obs-nte-doc`
`obs-nte-cfg`
`obs-nte-ref`

**Pattern**
`obs-nte-doc → obs-nte-cfg → obs-nte-ref`

---

### Scripts

**Strings**
`win-scr-cfg`
`win-scr-run`

**Pattern**
`win-scr-cfg → win-scr-run`

---

### Repo

**Strings**
`git-rpo-rev`
`git-rpo-cfg`

**Pattern**
`git-rpo-cfg → git-rpo-rev → win-scr-cfg`

---

### cPanel

**Strings**
`cpl-fil-pub`
`cpl-scr-run`
`cpl-fil-rev`
`cpl-mai-cfg`

**Flow**
`llm-agt-ses → dol-tic-crt → cpl-scr-run → dol-tic-end`

---

### TOGAF Phase

**String**
`tog-doc-rev`

**Pattern**
`obs-nte-doc → tog-doc-rev → fla-dis-crt`

**Flow**
`obs-nte-crt → fla-dis-crt → tog-doc-rev 
