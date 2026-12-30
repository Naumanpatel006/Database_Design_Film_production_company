<div align="center">

# 🎭 Entre Bambalinas

**Relational database design for performing arts companies**

[Overview](#-overview) • [Documents](#-documents) • [Design Decisions](#-design-decisions) • [Roadmap](#-roadmap)

</div>

---

## 📖 Overview

Conceptual and logical database design covering actors, plays, productions and theatre festivals. Built as a database design assignment.

| Area | What the database handles |
| --- | --- |
| 🏢 **Companies** | Contact details and multiple phone numbers |
| 🧑‍🎤 **Actors** | Membership periods (including rejoining) and artistic director appointments |
| 📜 **Plays** | Playwrights, genres and characters |
| 🎬 **Productions** | Revivals, principal performers and understudies |
| 🏆 **Festivals** | Editions, programmed productions, winners and jury members |

## 📂 Documents

| File | Contents |
| --- | --- |
| [ER diagram](diagrams/er-model.drawio.png) | Conceptual model in Chen-inspired notation, drawn in draw.io |
| [Design documentation](docs/er-design.pdf) | Assumptions, entities, relationships and integrity constraints |
| [Relational schema](docs/relational-schema.pdf) | 16 relations with primary and foreign keys |

## 💡 Design Decisions

| Decision | Reason |
| --- | --- |
| **Membership is its own entity** | `CAST_MEMBERSHIP` stores a start and end date for each period, so an actor can rejoin a company without losing history. |
| **Director appointments are separate from membership** | `ARTISTIC_DIRECTOR_APPOINTMENT` records exactly when a cast member held the role. |
| **`CHARACTER` is a weak entity** | A character number is only unique within its play, so the key is `(Play_ID, Character_Number)`. |
| **Performing is a ternary relationship** | `PERFORMS` links an actor, a character and a production, because the same character can have different performers in different productions. Performers don't need to belong to the producing company. |
| **Revivals are recursive** | A revival is a new production that references an earlier one through `Original_Production_ID`, so the original record stays unchanged. |
| **Performance counts belong to the relationship** | `Number_Of_Performances` is stored in `PROGRAMMED_IN`, since it depends on both the production and the festival edition. |

## ⚖️ Business Rules

These rules need additional constraints or triggers in an implementation:

- A company has at most one active artistic director.
- Membership periods for the same actor and company don't overlap.
- A director appointment falls within its membership period.
- A revival has the same company and play as the original, with no cycles.
- A festival winner must be programmed in that edition.

## 🚀 Roadmap

The project covers conceptual and logical design. It doesn't include a SQL implementation yet.

- [ ] Write `schema.sql` with keys and constraints
- [ ] Add sample data
- [ ] Write queries for the main information requirements
- [ ] Implement the business rules

---

<div align="center">

Designed by <b>Nauman Patel</b>

</div>