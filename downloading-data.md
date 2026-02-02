# Download model data

To make it easier for researchers to export data for analysis, the Admin UI now supports downloading:

- All models in individual files in a JSON format (and zipped into a single file)
- All database data in JSON format


## Features

Filenames use local server time, and include:

- timestamp
- teacher name
- classroom name
- group name
- model name
- de-duplication, e.g.  (1),  (2), etc.


Each model has three formats available

- `*.json` is raw json for each model
- `*.md` is markdown output, but includes a mermaid representation. Open in Typora to review.
- `*.mmd` is mermaid-only output.


## About the Mermaid Graph
This is a pretty bare bones implementation of mermaid graphs. It isn't meant to be comprehensive, but just to provide a quick at-a-glance view of model data. We expect that you would dive into the markdown data for more details.

We tried to emulate the rounded "stadium" (aka gel caps) shape for outcomes, but Mermaid does not allow that shape for the parents of any nested graphs.
It is next to impossible to render a complex graph without running into layout issues. You can always modify the mermaid if you want to tweak the layout.

We're using the `elk` layout.  NOTE that the elk layout doesn't render on every mermaid implementation (Neither github's wiki nor Typora support the layout).  Use Mermaid Live to see elk in action.


Implemented with [#153](https://github.com/theRAPTLab/meme-2023/pull/153)

---

## Example Output

# Model: nested
Unit: Example Unit
Classroom: a
Teacher: abc
Group: abc
Students: bob, ben
Date Modified: 2026-01-31T19:39:36.351Z


## Objects

### ENTITIES
- Fish: This is a fish
  - Mouth: Fish mouth

- shark: No sub

### OUTCOMES
- Food: Anything food
  - Algae: A type of food
    - plankton: sub sub plankton
      - Kriton: 
  - Shrimp: Another type of food

### PROCESSES
- Mouth --> Algae: eats (Fish eats by sucking)
- Mouth <--> Shrimp: eats (Fish eats by chewing)
- shark --> Fish: eats (chew em up yum)

### EVIDENCE
- Fish [Resource: 1]: Fish has nothing to do with Ammonia
- Algae [Resource: 2]: Simulation of algae?
- [ref:undefined] [Resource: 2]: 




## Mermaid Flowchart

```mermaid
---
config:
   layout: elk
---

flowchart TD
    subgraph 1["<b>Fish</b><br/>This is a fish"]
            2(["<b>Mouth</b><br/>Fish mouth<br/>"])
    end
    subgraph 3["<b>Food</b><br/>Anything food"]
        subgraph 4["<b>Algae</b><br/>A type of food"]
            subgraph 24["<b>plankton</b><br/>sub sub plankton"]
                27("<b>Kriton</b>")
        end
        end
        5("<b>Shrimp</b><br/>Another type of food")
    end
    25(["<b>shark</b><br/>No sub"])
    2 -->|"<b>eats</b><br/>Fish eats by sucking"| 4
    2 <-->|"<b>eats</b><br/>Fish eats by chewing"| 5
    25 -->|"<b>eats</b><br/>chew em up yum"| 1

```


## Comments

*Comments marked as "Read" are shown as [x] in the comments below.*

### REF: Fish (e1)
- [x] [1/30/2026, 12:30:24 PM] BEN-QPIX (cmt): ["new comment which is mine and unread"]

### REF: Mouth (e2)
- [x] [1/30/2026, 11:52:57 AM] BOB-Z4IN (cmt): ["Should \"mouth\" but a sub-property?"]
- [x] [1/31/2026, 11:25:58 AM] BOB-Z4IN (cmt): ["New comment"]

### REF: eats (m7)
- [x] [1/30/2026, 12:13:06 PM] BOB-Z4IN (cmt): ["This eats shrimp"]

### REF: Project
- [x] [1/30/2026, 11:53:58 AM] BOB-Z4IN (evidence): ["Some","Some evidence has been added."]
  - [x] [1/30/2026, 11:54:27 AM] BOB-Z4IN (cmt): ["Oh this is a nested reply"]
  - [x] [1/30/2026, 12:30:34 PM] BEN-QPIX (cmt): ["I don't believe you .  not marked read"]
- [x] [1/30/2026, 11:54:16 AM] BOB-Z4IN (cmt): ["But not a whole lot"]






