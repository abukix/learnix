# learnix

My DevOps engineering notes, written in my own words and organized for technical interviews.

## Why

Notes copied from a course or a doc are quick to write and hard to review. Each note here explains one concept in plain language, shows commands or config I actually ran, connects it to how it shows up in real systems, and ends with the questions an interviewer is likely to ask, plus the answer I would give out loud.

These are personal notes for now. They may open up to contributions later.

## Structure

```
learnix/
├── _TEMPLATE.md        Format every note follows
├── glossary.md         Short definitions of common terms
├── cheatsheets/        Quick syntax lookup, one file per topic
└── devops/
    ├── 01-python/      One folder per topic, one file per concept
    └── 02-linux/
```

- One folder per topic, numbered in the order I study them.
- Each topic starts with `00-overview.md`: what it covers and a checklist of concepts.
- One file per concept, written from [`_TEMPLATE.md`](_TEMPLATE.md). Notes stand on their own, with no course stories or exercises.
- Commands and config are run and verified before they go in a note.

## Roadmap

| # | Topic | Status |
|---|---|---|
| 01 | Python | In progress |
| 02 | Linux | Not started |
| 03 | Shell scripting | Not started |
| 04 | Git | Not started |
| 05 | Networking | Not started |
| 06 | Containers (Docker) | Not started |
| 07 | Kubernetes | Not started |
| 08 | CI/CD | Not started |
| 09 | Cloud (AWS) | Not started |
| 10 | Infrastructure as code | Not started |
| 11 | Observability | Not started |

The order may change as I go. A topic gets its folder when I start it.

## Conventions

- One commit per note or study session.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/), for example `docs(linux): add permissions note`.
- Started 2026-10-01.
