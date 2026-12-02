---
rfc: CTF
apc:
aoc:
otc: TXO
labels:
  - Framework AI
---

# CTF — Categories, Tags & Fields


- **Convention:**  —   FAI Code Set. FCS=(`rfc` `apc` `aoc` `otc` ·  )
- BUS tags, SAI Level Cats..

## Set (ctf) per APP

| OBS                  | DOL                      | WOR        | FLA  | NCL  | FMA           |
| -------------------- | ------------------------ | ---------- | ---- | ---- | ------------- |
| `categories`         | Ticket Group             | Categories | —    | —    | Course cats   |
| `tags`               | Tags/Cats                | —          | Tags | tags | —             |
| `fields`             | Complementary attributes | —          | —    | —    | Custom fields |
| `labels` =SLC        | —                        | —          | —    | —    | Labels        |
| **Sync** — NCL       | FCS                      | SLC        | FMA (SLC) | OBS | FLA (SLC) |
| FAI Code Set ( FCS ) |                          |            |      |      |               |


### Dolibarr
- **C** = Ticket Group (`c_ticket_category`) — one per agent.
- **T** = ticket Tags/Categories (`llx_categorie` type 12, `000XXX — Name`) — FCS codes in use.
- Other object types: no CTF (project · KM · event empty).
- Request Type (`c_ticket_type`) · severity — ticket fields, not CTF.

### Nextcloud
- **System tags** = SLC
- Per-tag fields: `display-name`, `user-visible`, `user-assignable`.

### WordPress
- **Categories** = Topic and SLC + `Uncategorized`.

### Flarum
- **Tags** = TOGAF phase tags + utility (`general tasks announcements dev`) + BUS tags and SLC.

### Obsidian
- Frontmatter `tags`: FAI codes set. ctf, labels , default.
