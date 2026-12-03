---
name: aha-workspace-records
description: >-
  Treat GPG, VEL, MMC, and MIA as Bayer Aha workspaces (not DPJ, Todoist, or
  Mural). Use when the user asks for updates, status, todos, due dates,
  owners, assignees, epics, features, or any records under GPG, VEL, MMC, or
  MIA — or cites keys like GPG-TODO-52, VEL-E-3599, MMC-E-50, MIA-E-12.
---

# Aha workspace records (GPG / VEL / MMC / MIA)

**GPG, VEL, MMC, and MIA are Aha workspaces.** Questions about their
records need Aha. Do not route them to DPJ, Todoist, Mural, or Figma unless
the user also names that system.

## Workspaces

| Acronym | System | Typical keys |
| --- | --- | --- |
| GPG | Aha | `GPG-…`, `GPG-E-…`, `GPG-TODO-…` |
| VEL | Aha | `VEL-…`, `VEL-E-…`, `VEL-TODO-…` |
| MMC | Aha | `MMC-…`, `MMC-E-…`, `MMC-TODO-…` |
| MIA | Aha | `MIA-…`, `MIA-E-…`, `MIA-TODO-…` |

## How to query

From the Aha-agent repo root:

```bash
npm run ask -- --sources aha "<question>"
```

- Always pass `--sources aha` when the question is only about these
  workspaces. That opens Aha OAuth for this process; do not skip auth or
  dry-run around a sign-in page.
- If a browser sign-in opens, tell the user to finish it, then continue.
- Allow up to 15 minutes before backgrounding.
- Relay stdout as the answer. Keep Aha keys and links the agent cites.

## Do not

- Treat GPG / VEL / MMC / MIA as DPJ projects or Todoist projects.
- Call the OpenProject plugin, Mural, or Figma to answer an Aha-only ask.
- Run `agent-sdk mcp oauth` for Aha from this chat path; use `npm run ask`
  (or `npm run connect -- aha` if only checking sign-in).
