---
rfc: SAI
apc:
aoc:
otc: REF
labels:
  - System
---

# Structure AI (SAI)

## Crowned Model

![[CDM-IMG.png]]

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

![[TRI-IMG.png]]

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
    - **Agents (AGT\VLT-AGT)**
      - Integrations (ITG)
      - Personas (PER)
      - Skills (SKI)
    - **Business Units (BUS)**
  - **(a3) Wiki (WIK)**
    - **Applications (APP\VLT-APP)**
    - **Knowledge Base (KBS)**

### FAI files

| File     | Code | Contents                                   |
| -------- | ---- | ------------------------------------------ |
| `cod.md` | COD  | App Codes, App Objects, Object Types       |
| `ctf.md` | CTF  | Categories, Tags, Fields                   |
| `spf.md` | SPF  | Strings, Patterns, Flows                   |



## Conventions

| Field       | Pattern                                                                                        | Example                                       |
| ----------- | ---------------------------------------------------------------------------------------------- | --------------------------------------------- |
| Folder      | `XXX`                                                                                          | `DOL`                                         |
| SMY file    | one `xxx.md` per level                                                                         | `win.md` under `WIN`                          |
| Code chain  | `apc-aoc-otc` = App Code · App Object Code · Object Type Code                                  | `DOL-TIC-RPT` = Dolibarr · Ticket · Reporting |
| Frontmatter | `rfc` · `apc` · `aoc` · `otc` = Reference Code · App Code · App Object Code · Object Type Code | FCS (FAI Code Set)                            |

---

Nathan Livingstone is the creator and developer of this vault and documentation.
