[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextView

> This private repository is initialized from the Framework specification. Implementation, release and operational readiness require separate review. The original Framework material and history are preserved.
>
> [Source specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextView/README.md) · [Planning and analysis](https://github.com/human-centered-computing/nextroadmap/tree/main/NextView)

> **README language standard:** English is canonical and the fallback. The eight README translations can be selected above. [HCC policy](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## Repository and module dependencies

- **Independent product repository:** [NextView](https://github.com/human-centered-computing/nextview)
- [Framework repository catalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)

**Related modules and repositories (design references; not proof of runtime integration):**

- [NextRole](https://github.com/human-centered-computing/nextrole) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextRole/README.md)
- [NextData](https://github.com/human-centered-computing/nextdata) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextData/README.md)
- [NextReport](https://github.com/human-centered-computing/nextreport) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextReport/README.md)
- [NextResult](https://github.com/human-centered-computing/nextresult) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextResult/README.md)

## Purpose

NextView is the NextLife application workspace for reusable user interface views, dashboards, and information presentation.

## Design and acceptance criteria (proposed)

Specify accessible, responsive, localized interface components, keyboard navigation and permission-aware rendering. Interface visibility must not replace backend authorization.

## Architecture

Application-specific configuration, interfaces, and integrations belong here. Shared open-source Core components should remain independently versioned and be referenced through the central [Core catalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md), rather than copied into this module.

## Existing work

The personal NextLife repository contains an [existing NextView app workspace](https://github.com/muratdelen/NextLife/tree/main/apps/NextView). It is a reference for later assessment and migration; **its source code and configuration have not been copied here**. Review dependencies, licenses, privacy, and secrets before any migration.

**Status:** Documentation scaffold only; this repository does not yet contain the migrated application implementation.
