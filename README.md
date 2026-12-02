# Structure AI (SAI)

Structure AI is an Environment - a structure methodology for AI agents, includes the **Crowned Model** and **Framework AI (FAI)**. This repository is an [Obsidian](https://obsidian.md) vault that defines the reference-code taxonomy and folder structure from which the operational vault is derived.

![SAI](SAI-IMG.png)

## Crowned Model

![Crowned Model](CDM-IMG.png)

```
              /\
       /\    /  \    /\
  /\  /  \  /    \  /  \  /\
 /  \/    \/      \/    \/  \
|CPL  RPO  OBS  WOR  NCL  EXT  DOL|
 \_______________________________/
```

| #   | Code | Label        |     |
| --- | ---- | ------------ | --- |
| 1   | CPL  | cPanel       | PLA |
| 2   | RPO  | Repositories | —   |
| 3   | OBS  | Obsidian     | APP |
| 4   | WOR  | WordPress    | APP |
| 5   | NCL  | Nextcloud    | APP |
| 6   | EXT  | External     | —   |
| 7   | DOL  | Dolibarr     | APP |

## Triad

![Triad](TRI-IMG.png)

| Code | Label        | Root         |
|------|--------------|--------------|
| CBR  | Chamber      | `C:\CBR-SAI` |
| VLT  | Vault        | `C:\VLT-SAI` |
| RPO  | Repositories | `C:\RPO-SAI` |

## Structure

1. **System (SYS)**
2. **Platforms (PLA)**
   - cPanel (CPL)
   - Windows (WIN)
3. **Frameworks (FRA)**
   - FAI
   - TOGAF (TOG)
   - Blockchain (BCH)
   - Kubernetes (K8S)

### FAI folders

- **(a) Organization (ORG)**
  - **(a1) Governance (GOV)**
  - **(a2) Operations (OPS)**
    - **Agents (AGT)**
      - Integrations (ITG)
      - Personas (PER)
      - Skills (SKI)
    - **Business Units (BUS)**
  - **(a3) Wiki (WIK)**
    - **Applications (APP)**
    - **Knowledge Base (KBS)**

### FAI files

| File     | Code | Contents                             |
| -------- | ---- | ------------------------------------ |
| `cod.md` | COD  | App Codes, App Objects, Object Types |
| `ctf.md` | CTF  | Categories, Tags, Fields             |
| `spf.md` | SPF  | Strings, Patterns, Flows             |

## Conventions

| Field       | Pattern                                                                                        | Example                                       |
| ----------- | ---------------------------------------------------------------------------------------------- | --------------------------------------------- |
| Folder      | `XXX`                                                                                          | `DOL`                                         |
| SMY file    | one `xxx.md` per level                                                                         | `win.md` under `WIN`                          |
| Code chain  | `apc-aoc-otc` = App Code · App Object Code · Object Type Code                                  | `DOL-TIC-RPT` = Dolibarr · Ticket · Reporting |
| Frontmatter | `rfc` · `apc` · `aoc` · `otc` = Reference Code · App Code · App Object Code · Object Type Code | FCS (FAI Code Set)                            |

## Repository layout

```
000SAI/
├── sai.md                          SAI SMY file
├── SAI-IMG.png                     The SAI environment image
├── CDM-IMG.png                     Crowned Model image
├── TRI-IMG.png                     Triad image
└── SYS/                            System
    └── PLA/                        Platforms
        ├── CPL/                    cPanel
        └── WIN/                    Windows
            └── FRA/                Frameworks
                ├── BCH/            Blockchain
                ├── FAI/            Framework AI
                │   ├── cod.md      App Codes, App Objects, Object Types
                │   ├── ctf.md      Categories, Tags, Fields
                │   ├── spf.md      Strings, Patterns, Flows
                │   └── ORG/                Organization
                │       ├── GOV/            Governance
                │       ├── OPS/            Operations
                │       │   ├── AGT/        Agents
                │       │   │   ├── ITG/    Integrations
                │       │   │   ├── PER/    Personas
                │       │   │   └── SKI/    Skills
                │       │   └── BUS/        Business Units
                │       └── WIK/            Wiki
                │           ├── APP/        Applications
                │           └── KBS/        Knowledge Base
                ├── K8S/                    Kubernetes
                └── TOG/                    TOGAF
```

---

Created and maintained by Nathan Livingstone.
