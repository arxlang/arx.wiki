# ArxLang: Apache Arrow-native computing

**Funding proposal | 12 months | One full-time maintainer**  
Project: [ArxLang](https://github.com/arxlang/arx) · Author and lead maintainer: Ivan Ogasawara  
[ivan.ogasawara@gmail.com](mailto:ivan.ogasawara@gmail.com) · November 2026

## The opportunity

Apache Arrow has established open standards for exchanging columnar data between analytical systems. Yet developers building data-intensive applications still have to coordinate programming languages, native libraries, data representations and execution environments. ArxLang aims to make that integration a foundation of the programming language itself.

ArxLang is an open-source, statically typed, native-compiled programming language and compiler ecosystem for high-performance data processing and scientific computing. Its defining direction is to build upon Apache Arrow C++ as a first-class native data infrastructure, enabling applications and libraries to participate in the broader Arrow ecosystem through shared, open interoperability contracts.

Rather than rebuilding established computational libraries, Arx will combine native compilation with existing open-source infrastructure, including Arrow Compute and specialized numerical libraries. Compatible applications should be able to exchange data without unnecessary copies, with explicit conversions when required.

## Why Arx, and why now?

Arx already has a functional compiler, reusable AST and semantic analysis infrastructure, LLVM code generation and foundational native Arrow integration. This proposal advances an existing project rather than starting a new compiler from scratch.

The distinctive investment is the combination of language-level data abstractions, Arrow-backed native computation and an extensible compiler architecture. The aim is to enable independent Arx libraries to integrate with external data and computational systems without requiring bespoke compiler changes for each integration.

Arx complements existing Python, Arrow and scientific computing ecosystems; it does not seek to replace them. Its intended users include scientific software developers, data engineers, researchers and developers of native computational applications.

## Sponsor recognition

ArxLang will publicly acknowledge financial support on its official website, GitHub repositories and social media channels, subject to sponsor preferences. Recognition will also be included in relevant project communications, while preserving the project’s technical independence.

## What the funding will deliver

| Milestone | Expected outcome |
|---|---|
| Months 1–3 | Verified semantic compiler boundary, modular LLVM generation and priority language improvements. |
| Months 4–6 | First-generation Arrow data stack: supported data containers, compute kernels, batch streaming, IPC/Parquet/CSV and native data interchange. |
| Months 7–9 | Reusable native binding and packaging workflow; ADBCx database connectivity reference library; initial asynchronous task coordination and CPU parallel processing. |
| Months 10–12 | Foundational numerical routines, initial SciArx and Vizx releases, and integrated scientific/data-processing demonstrations. |

The Arrow stack is the central deliverable. Its completion will be measured against a documented supported capability matrix, automated PyArrow round trips and a second external Arrow integration. Zero-copy interchange will be demonstrated where compatible layouts and ownership rules permit it. ADBCx will demonstrate independent database connectivity through an existing ADBC driver, importing query results as Arrow batches. Flight SQL interoperability, distributed execution and LibTorch integration are optional extensions.

## Public benefit and accountability

All funded software, documentation, examples and benchmark methodology will be publicly available under appropriate open-source licenses. Four quarterly reports and three reference applications will demonstrate progress in scientific analysis, bounded-memory data processing and numerical modeling.

Technical communication will support adoption through 12 articles, six videos, four online workshops and six tutorials, with reusable learning materials and contributor onboarding.

## Institutional partnership and community

[Open Science Labs](https://opensciencelabs.org/) is ArxLang’s institutional partner, providing access to fiscal sponsorship through [Open Source Collective](https://www.oscollective.org/). Through Open Science Labs, ArxLang has also participated in Google Summer of Code (GSoC), which has helped advance the project and engage contributors. This relationship provides an established foundation for community development and financial administration of the proposed program.

## Funding request

We seek **US$124,800** for 12 months of full-time development, including the 10% Open Source Collective fee ($12,480). The $112,320 net project budget covers $96,000 in engineering, $8,000 in infrastructure, equipment and travel, $6,000 in technical communication, $1,000 in external technical review and $1,320 in transaction costs.

Full and partial sponsorship are welcome; multiple sponsors may fund distinct milestones without overlapping costs. Financial contributions and project expenditures are publicly recorded through [Open Collective](https://opencollective.com/osl/projects/arxlang). The accompanying implementation plan defines scope, engineering capacity, acceptance criteria and risks.

**Contact:** Ivan Ogasawara · [ivan.ogasawara@gmail.com](mailto:ivan.ogasawara@gmail.com) · [Project repository](https://github.com/arxlang/arx)

Technical references: [Arrow C Data Interface](https://arrow.apache.org/docs/format/CDataInterface.html), [Arrow C Stream Interface](https://arrow.apache.org/docs/format/CStreamInterface.html), [Arx architecture proposal #215](https://github.com/arxlang/arx/issues/215).
