# Example Library Network – Architecture Landscape

A complete, **fictitious** example of the [Architecture Landscape](https://github.com/knowhawk/architecture-landscape) template: the enterprise architecture of a public library network, modelled through the method of the NATO Architecture Framework (NAF) v4.1, in ArchiMate 3.2 with [Archi](https://www.archimatetool.com/).

Example Library Network is not a real organisation. Its people are named by their role, its systems by their purpose; no real organisation, product or vendor appears. Real public standards and regulations are cited by their reference only. The example is an illustration, not a recommendation.

> Status: built on template **1.0**. Step **Establish Architecture Landscape (AL)** modelled: views A1 to A7 at level `1 Enterprise`, and the scope folders of the domains, the programme and the projects.

## The story

The network serves a medium-sized European city: a Central Library, 11 branch libraries, a Mobile Library and a Reserve Store, for about 60,000 registered readers. Physical loans decrease, digital loans grow, and the library system reaches the end of its support in 2027.

The programme **Digital Library** moves the network from the plateau *Library Network 2026* to *Digital Library 2027* and *Digital Library 2028*: a cloud library services platform, self-service lending with RFID kiosks, a reader app and a catalogue shared with the partner schools.

| Level | Scope |
|---|---|
| `1 Enterprise` | The library network as a whole |
| `2 Domain` | Reader Services, Collection Services |
| `3 Programme` | Digital Library |
| `4 Project` | LMS Replacement, Self-Service Lending |

## How the repository is used

This repository is the NAF **Workspace** of the example, as the template recommends:

- `main` holds the approved architecture; it is protected and changes only through pull requests;
- each piece of work has its own branch: `baseline/<topic>` to describe what exists, `initiative/<name>` for an architecture cycle, `change/<CR-id>` for a change request;
- a tag `baseline-<yyyy-mm-dd>` marks the approved architecture at the end of each NAF step.

## Opening the model

Clone the repository, or download `model.archimate`, and open it in Archi 5.11 or later. To follow the history of the branches, add it to Archi with the coArchi plug-in. The jArchi scripts of the template (release files of [Architecture Landscape](https://github.com/knowhawk/architecture-landscape/releases)) check and report on the model.

## Licence and trademarks

Example Library Network – Copyright © 2026 Olivier Sabbe.

This example is licensed under the [Creative Commons Attribution 4.0 International](LICENCE) licence (CC BY 4.0).

NAF concepts remain the property of NATO; the NAF v4.1 documents are cited by reference. ArchiMate® is a registered trademark of The Open Group. Archi® is a registered trademark of Phillip Beauvoir.
