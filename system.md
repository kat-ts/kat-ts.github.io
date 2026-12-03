---
title: System
permalink: /system/
layout: default
quote: Systems tend to expand to fill the known universe.
---
{% include divider.html %}

How I run things. This is a living document – it gets updated when something changes. It's not a system to adopt wholesale. It's a framework: a set of building blocks and the rules for combining them. If you find it useful, take the principles and build your own implementation. If you just want to know what I use, skip to [Implementation](#implementation).

## The idea

Strip complexity down to the simplest practical building blocks, then build a unified framework over them.

**The rules:**

- **Purpose dictates structure.** The structure should be implemented to serve a purpose and is evaluated against that purpose.
- **Optimisation requires structure.** You can't automate what you haven't defined. If something is expected to be optimised or repeated, it needs a clearly defined algorithm over structured data.
- **Use appropriate tools.** Don't add unnecessary layers. Use the tool that does the job, and question whether it's the right tool: is it the minimum that works or is it a microscope being used to hammer a nail? If a task can be done without adding a tool, don't add it.
- **Context switching is a costly operation.** Every context switch taxes working memory and costs time to rebuild focus. Minimise the number of places where a given type of data lives and the number of tools that touch it.
- **Minimise failure modes.** Every added component, assumption or clever shortcut is a way the system can break. Prefer the option with the fewest moving parts and the most transparent failure behaviour.
- **Work close to the substrate.** Pure data → a database (SQLite). Media and heavily-formatted text → the file system, edited with tools that treat files as files. The less black boxes there are in the system, the easier you can fix it when something goes wrong.
- **Reality check.** The system must be grounded in the context of the real world, how it affects the world – and how the world does / should / could affect it. The system should not be based purely on a model of how things *should* work and people *should* behave. If a rule exists for the sake of being there – and doesn't take into account reality of people interacting with it – rethink or cut it.
- **Own your data.** Master data lives in one place that is physically mine. No proprietary format, no cloud lock-in, no "export" that loses structure.
- **Offline-first.** Everything works without a network. Sync is a convenience, not a requirement.
- **Leave room.** The system is a support structure, not a cage. Its job is to free up cognitive resources – to handle the deficiency needs (survival, stability, maintenance) automatically – so that the surplus goes toward growth needs (creativity, experimentation). If maintaining the system consumes more energy than it saves, it's too complex.

**The rule to rule them all:**

> "And sin, young man, is when you treat people as things. Including yourself. That's what sin is."
> 
> "It's a lot more complicated than that—"
> 
> "No. It ain't. When people say things are a lot more complicated than that, they means they're getting worried that they won't like the truth. People as things, that's where it starts."
> 
> "Oh, I'm sure there are worse crimes—"
> 
> "But they *starts* with thinking about people as things..."
> 
> – *Granny Weatherwax, Carpe Jugulum*

## Core model

### Objects

An **object** is anything that has a state. A document, a database, a website, a body, a project, an organisation. The distinction doesn't matter. What matters:

- **Desired state** – what "good" looks like. Static. Defined once, revised occasionally.
- **Actual state** – where things are now. Dynamic. Changes with time, with work, with entropy.

The gap between the two is what drives action of a **subject** that has the ability to affect the object.

### Lifecycle

Every object moves through stages:

| Stage       | Symbol | What it signifies                                                                                                                                                                                             |
| ----------- | :----: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Creation    |   ◇    | An *object* between a state of non-existence and its primary desired state. A *project* that produces a new object. Or a *routine* tied to that project.                                                      |
| Maintenance |   ○    | An *object* that has reached its desired state. A *routine* that keeps an existing object in its desired state (including restoration). Or a one-off *project* that restores the object to its desired state. |
| Improvement |   △    | An *object* that has a new desired state that hasn't been reached yet. A *project* that changes an object to match its new desired state. Or a *routine*, standalone or tied to an improvement project.       |
| Retirement  |   ▽    | An *object* in the process of being removed from the system. A *project* that removes an object from the system. Or a *routine* tied to that removal.                                                         |
| Archive     |   □    | The *object*'s state after retirement. Still accessible, no longer maintained.                                                                                                                                |

The boundary between ◇ and ○ is the **primary desired state** – the point at which the object is "done enough" to stop being a project and start being a thing that needs upkeep.

### Routines

A **routine** is a recurring task tied to an object. Two kinds:

- **Object routine** – maintains the object's state (○) or the constant flow of minor "on the go" improvements (△). E.g. "Back up the database weekly." or "Minor improvements → Pin a shortcut to the panel".
- **Project routine** – tied to a specific project (◇, ○, △, ▽). E.g. "Check on the migration status every Monday."

Routines have periodicity. They repeat. They are not one-off.

### Projects

A **project** is a bounded piece of work with a start and an end. It produces a result: a new object (◇), a changed state (△) or a removal (▽).

### Processes

- **Managed** – a process with conscious, intentional participation. Has a status (`Open`, `In progress`, `Paused`, `Done`, `Cancelled`).
- **Unmanaged** – entropy. The object's state changes with time without anyone doing anything.

All managed processes are partially unmanaged. The unconscious component is always there. The system accounts for this by making maintenance routines explicit rather than assuming the object will hold its state on its own.

### Dashboards

A **dashboard** displays an object's state (actual vs. desired) and recommends actions to close the gap. One per object, or one per area covering multiple objects. Not mandatory. Useful when the number of object states exceeds what you can hold in your head.

## Taxonomy

### Areas

Life is divided into a small number of colour-coded **areas**. Every object belongs to one. The structure is the same regardless of software / other tools used for implementation.

| Colour | Area        | What it covers                                     |
| ------ | ----------- | -------------------------------------------------- |
| 🟣     | Body        | Physical health, sleep, movement                   |
| 🟠     | Knowledge   | Learning, skills, credentials, tools for cognition |
| 🟤     | Environment | Physical space, local context                      |
| 🔵     | Resources   | Assets, money, associated tools and infrastructure |
| 🔴     | Culture     | Media, aesthetics, meaning, social context         |
| 🟡     | Connections | People, relationships                              |
| 🟢     | Exchange    | Paid work, client relationships, business          |
| ⚪️     | System      | The system itself – its rules, its maintenance     |

Areas define **scope**: what a subject can perceive and influence. They also encode **controllability** – how many steps separate a subject with a consciousness from affecting the thing. Body is one step. Environment is two. Culture is three. Exchange system adopted by culture is four.

### Asset types

Assets (things you own or control) split along two axes:

|                          | Liquid                  | Illiquid                                  |
| ------------------------ | ----------------------- | ----------------------------------------- |
| **Physical**             | Cash, vehicles          | Real estate, equipment, collectibles      |
| **Non-physical** | Savings, stocks, crypto | Domain names, patents, business interests |

Liquid assets are fungible within an exchange system. Illiquid assets are not. The distinction matters for planning.

### Object collections

Object top-level collection within the system is defined by its desired state and intended audience:

| Collection                            | Desired state                                                                                                                                            |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Library** (personal reference)      | Easy access, low maintenance, protected from unauthorised access, genuinely needed                                                                       |
| **Archive** (historical record)       | Easy access, low maintenance, protected, *hypothetically* needed (low probability, high value if it happens)                                             |
| **Gallery** (shared with an audience) | Easy access *for the audience*, useful or interesting *to the audience*, low maintenance, protected, ready for the audience to use in their own purposes |

A gallery is a library with an audience. The audience changes the desired state: it's no longer "I can find it" but "they can find it and it works for them."

## Implementation

### Data formats

| Type            | Format                 | Why                                                           |
| --------------- | ---------------------- | ------------------------------------------------------------- |
| Text / notes    | Markdown               | Universal, diffable, renders everywhere, works in any editor. |
| Relational data | SQLite                 | Single file, zero-config, queryable, portable, battle-tested. |
| Tabular data    | CSV                    | Fallback for quick SQLite table export. Simple, no lock-in.   |
| Diagrams        | Mermaid                | Text-based, versionable, renders in Obsidian and GitHub.      |
| Media           | JPEG / MP4 / WAV / PNG | Standard formats. Metadata in EXIF.                           |

If it's pure data, it goes in the database. If it's media or freeform text, it's a file on the file system.

### Architecture

<pre class="mermaid">
flowchart LR
    subgraph Vault["Laptop + USB HDD"]
        direction TB
        SQLite["SQLite"]
		MD["Markdown"]
		Media["Media"]
		Scripts["Scripts"]
    end
    subgraph External
        direction TB
        Phone["Phone"]
        Backups["Backups (3-2-1)"]
    end
    Vault <-->|Syncthing| Phone
    Vault --> Backups
</pre>

- **Laptop** is the primary machine.
- **Phone** mirrors the vault via Syncthing (LAN or Wi-Fi – no internet required for LAN sync).
- **Sync** is file-level. No proprietary sync engine. If Syncthing dies, the files are still there.
- **Backups** follow 3-2-1: three copies, two media types, one off-site.

### Tools

#### Laptop (macOS)

| Tool                     | Role                                    | Why this one                                                                   |
| ------------------------ | --------------------------------------- | ------------------------------------------------------------------------------ |
| Obsidian + plugins       | Notes, tasks, calendar, version control | Works on plain files. No proprietary format. Plugin ecosystem covers the rest. |
| VS Code + SQLite3 Editor | Querying and editing the database       | More suitable for non-generic work with the database file.                     |
| Syncthing                | File sync with phone                    | P2P, open source, works without internet.                                      |
| rclone                   | Duplicate detection, cloud backup       | One tool for all cloud providers.                                              |
| PiGallery2               | Image gallery with metadata search      | Self-hosted, queries EXIF directly.                                            |

#### Phone (Android)

| Tool | Role |
|---|---|
| Obsidian + plugins | Same vault, same plugins as laptop. |
| Syncthing | File sync with laptop. |
| Termux | Terminal. Runs Python scripts on-device. |
| FastPhotoTagger | Photo metadata editing. |

### Naming convention

Objects, routines, and projects follow a prefix system:
{area} {object-type} {name} – {lifecycle-stage} {label}


Example: `🔵 ○ Liquid Assets – ↻ Tax Return – ⦿ 2026`

- `🔵` – area (Resources)
- `○` – object type (maintenance of an object)
- `↻` – it's a routine
- `⦿ 2026` – occurrence instance, year

The convention is consistent across all tools. If you see the prefix, you know the area, the type, and the stage without opening the note.

## What this isn't

- Not (just) a productivity system. It's a data-management and object-tracking system that happens to include tasks and notes.
- Not a template. The areas, the tools, the scripts – all specific to one person's life. The principles transfer. The implementation doesn't.
- Not finished. It's a first version. Things will be added, removed and renamed. The open questions are listed below and will be resolved as they resolve.

## Adapting this

If you're building something similar:

1. **Start with the principles, not the tools.** Strip your current setup down. What's the simplest tool that does the job? What format is the data actually in? Where does it live?
2. **Pick your building blocks.** Object, routine, project, state. Those four are enough. Everything else is combination.
3. **Pick your substrate.** Database for relational data. File system for everything else. Don't add a third layer.
4. **Pick your areas.** Five to eight. Colour them. Make them exhaustive and mutually exclusive.
5. **Write your desired states.** For each object, one sentence. What does "good" look like? If you can't write it, you don't know what you're maintaining.
6. **Add tools last.** Only when a manual process is costing you more time than the tool costs to set up.

The software will change. The structure shouldn't need to.

## Open questions

These are unresolved. They're listed here so they're visible, not buried.

- Naming convention for objects that aren't managed processes (no status, no periodicity). Current proposal: same prefix system, minus the stage symbol.
- Where Legal / Compliance / Security lives in the taxonomy. Currently in 🟤 (Environment) as "rules of the system I operate within." May need its own slot.
- Ownership vs. access. An object can be accessed without being owned. The current model assumes ownership. Needs a distinction.
- Organisation as an object type. A company, a school, a bank – is it an object, a tool, or a context? Currently treated as context. Unclear if that's right.
- Negative assets. Things that cost you without providing value. Do they get tracked? At what threshold?
- The theory layer (subject, environment, will vectors, consciousness). Early. Not written up. Will be, when it stabilises.

## References

The section doesn't cover everything I want to mention and will be updated as the document grows.

- [Mermaid](https://mermaid.js.org/) – diagramming as text. The architecture diagram on this page is a Mermaid flowchart.
- *Systemantics* by John Gall – the author after my own heart.
- Many a conversation with dear friends of mine.

{% include divider.html %}

*Consolidated by Brave AI from personal working notes. Ideas and structure are mine; wording and formatting are a collaboration. The notes were written and rewritten over several months; this is the first version written for an audience rather than for myself.*
