
<div align="center">

# MPICH Project Wiki

[![Latest release](https://img.shields.io/github/v/release/pmodels/mpich?label=release&color=0b7285)](https://www.mpich.org/downloads/)
[![Issues](https://img.shields.io/github/issues/pmodels/mpich?color=5f3dc4)](https://github.com/pmodels/mpich/issues)
[![ACM Software System Award](https://img.shields.io/badge/ACM_Software_System_Award-2024-c92a2a)](https://www.mpich.org/2025/05/01/mpich-receives-2024-acm-software-system-award/)

[Website](https://www.mpich.org/) &nbsp;·&nbsp;
[Downloads](https://www.mpich.org/downloads/) &nbsp;·&nbsp;
[Documentation](https://www.mpich.org/documentation/guides/) &nbsp;·&nbsp;
[Mailing Lists](https://www.mpich.org/support/mailing-lists/) &nbsp;·&nbsp;
[Issues](https://github.com/pmodels/mpich/issues) &nbsp;·&nbsp;
[Discussions](https://github.com/pmodels/mpich/discussions)

</div>

---

Welcome to the MPICH GitHub wiki.

This wiki holds **living, developer-facing material**: usage guides for specific
machines, Technical Steering Committee notes, BoF materials, and selected design
documentation. For release tarballs, manpages and user guides, start at
[mpich.org](https://www.mpich.org/).

### Where should I go?

| I want to… | Go to |
| --- | --- |
| **Install or upgrade MPICH** | [Downloads](https://www.mpich.org/downloads/) · [Guides](https://www.mpich.org/documentation/guides/) |
| **Run MPICH on a specific machine** | [Usage Guides](#usage-guides) below |
| **Ask a question or report a bug** | [discuss@lists.mpich.org](https://www.mpich.org/support/mailing-lists/) · [GitHub Issues](https://github.com/pmodels/mpich/issues) |
| **Contribute code** | [Contributing](#contributing) below |
| **Follow project direction** | [TSC Notes](#tsc-notes) · [GOVERNANCE.md](https://github.com/pmodels/mpich/blob/main/GOVERNANCE.md) |

---

## 🖥️ Usage Guides

Getting MPICH running on major facilities.

- [Using MPICH on Aurora@ALCF](https://github.com/pmodels/mpich/wiki/Using-MPICH-on-Aurora%40ALCF)
- [Using MPICH on Crusher@OLCF](https://github.com/pmodels/mpich/wiki/Using-MPICH-on-Crusher%40OLCF)
- [Using MPICH on Summit@OLCF](https://github.com/pmodels/mpich/wiki/Using-MPICH-on-Summit%40OLCF)

## 🚀 MPICH Release Schedule

MPICH follows an annual release schedule. The main branch tracks development of the next release series, while an active stable branch is maintained for the current release series.

For example, in 2026, the current release series is 5.0.x, maintained in the 5.0.x branch, while the next release series, 5.1.x, is developed in the main branch. The first feature-complete beta release is typically scheduled for November. At that point, we create a new stable branch for the upcoming release series, while the main branch begins development of the following release series.

The first GA (General Availability) release is typically scheduled for January. Multiple point releases are made throughout the year as critical fixes and other important changes accumulate. Alpha releases may also be provided from the main branch when major new features are under development.

## 🌿 Active Branches

| Branch | Purpose | Branch Manager |
| --- | --- | --- |
| [`main`](https://github.com/pmodels/mpich/tree/main) | Default development branch | Hui Zhou ([@hzhou](https://github.com/hzhou)) |
| [`5.1.x`](https://github.com/pmodels/mpich/tree/5.1.x) | 5.1 series stable releases | Ken Raffenetti ([@raffenet](https://github.com/raffenet)) |
| [`5.0.x`](https://github.com/pmodels/mpich/tree/5.0.x) | 5.0 series stable releases | Sonja Happ ([@sonjahapp](https://github.com/sonjahapp)) |
| [`aurora_test`](https://github.com/pmodels/mpich/tree/aurora_test) | ALCF Aurora deployment branch | Colleen Bertoni ([@colleeneb](https://github.com/colleeneb)) |

## 📅 Weekly MPICH Development Meeting

MPICH development meetings are open to the public and held virtually every Thursday at 9:00 a.m. US Central Time. Agendas and the meeting link are announced one day ahead on the developer mailing list — [subscribe to `devel@lists.mpich.org`](https://mailman.cels.anl.gov/mailman3/lists/devel.lists.mpich.org) to receive them.


## 🗒️ TSC Notes

The Technical Steering Committee convenes twice a year; notes are published here.
See [GOVERNANCE.md](https://github.com/pmodels/mpich/blob/main/GOVERNANCE.md) for
membership and voting rules.

- [TSC Meeting 2026-09-03](https://github.com/pmodels/mpich/wiki/TSC-Meeting-2026-09-03)

## 📣 Events

Birds-of-a-Feather sessions — slides, notes and recordings.

| Year | Supercomputing | Community BoF |
| --- | --- | --- |
| 2026 | [SC26 BoF](https://github.com/pmodels/mpich/wiki/2026-Supercomputing-BoF) | — |
| 2025 | [SC25 BoF](https://github.com/pmodels/mpich/wiki/2025-Supercomputing-BoF) | — |
| 2024 | [SC24 BoF](https://github.com/pmodels/mpich/wiki/2024-Supercomputing-BoF) | [CASS 2024](https://github.com/pmodels/mpich/wiki/2024-CASS-Community-BoF) |
| 2023 | [SC23 BoF](https://github.com/pmodels/mpich/wiki/2023-Supercomputing-BoF) | [ECP 2023](https://github.com/pmodels/mpich/wiki/2023-ECP-Community-BoF) |
| 2022 | [SC22 BoF](https://github.com/pmodels/mpich/wiki/2022-Supercomputing-BoF) | [ECP 2022](https://github.com/pmodels/mpich/wiki/2022-ECP-Community-BoF) |
| 2021 | [SC21 BoF](https://github.com/pmodels/mpich/wiki/2021-Supercomputing-BoF) | [ECP 2021](https://github.com/pmodels/mpich/wiki/2021-ECP-Community-BoF) |

## 🔧 Developer Documentation

Design notes and internal conventions for people working inside the MPICH source.

- [Code Cleanup Procedure](https://github.com/pmodels/mpich/wiki/Code-Cleanup-Procedure)
- [Collective Algorithm Selection](https://github.com/pmodels/mpich/wiki/Collective-Algorithm-Selection)
- [General Queue (GenQ) Infrastructure](https://github.com/pmodels/mpich/wiki/General-Queue-%28GenQ%29-Infrastructure)
- [Advanced multi-threading support in CH4](https://github.com/pmodels/mpich/wiki/Advanced-multi-threading-support-in-CH4)
- [Required and optional features to support the ch4 ofi netmod](https://github.com/pmodels/mpich/wiki/Required-and-optional-features-to-support-the-ch4-ofi-netmod)
- [ABI Change Wishlist](https://github.com/pmodels/mpich/wiki/ABI-Change-Wishlist)

See also the [contributor documentation](https://www.mpich.org/documentation/contributor-docs/)
and the [legacy developer docs](http://wiki.mpich.org/mpich/index.php/Developer_Documentation)
on the older MediaWiki site.

---

## 🤝 Contributing
### Contribution to MPICH

Contributions to MPICH are welcome. There are two ways to contribute a change.

#### Pull requests

You are welcome to contribute directly by opening a
[pull request](https://github.com/pmodels/mpich/pulls). We need a
[contribution agreement](https://www.mpich.org/documentation/contributor-docs/)
in place before we can accept your code. See
[CONTRIBUTING](https://github.com/pmodels/mpich/blob/main/CONTRIBUTING) for the
steps.

#### Issue as PR (under consideration)

As more code is written with the help of AI, a clear description of a problem is
often worth as much as the patch that fixes it. For simple fixes, we are
considering an "Issue as PR" model, where your issue is the contribution:

1. **You report the issue.** [Open an issue](https://github.com/pmodels/mpich/issues/new/choose)
   with a reproducer and enough detail to act on: the MPICH version and
   configuration, what you expected, and what happened. If you know the cause or
   how to fix it, describe that too.
2. **We produce the fix.** A maintainer points their AI tools at your issue to
   write the final code, then reviews, tests and merges it like any other change.
3. **You get the credit.** We thank you in the commit message of the fix and add
   your GitHub user ID to the
   [CONTRIBUTORS](https://github.com/pmodels/mpich/blob/main/CONTRIBUTORS) file,
   which lists everyone who contributes to MPICH, not only those who contribute
   code. If you prefer to be listed by name, tell us in the issue.

You don't need to write or submit any code for this. Larger changes, such as new
features or design changes, are better discussed first in an issue, on
`devel@lists.mpich.org`, or at the weekly development meeting.

We welcome feedback on this model on `devel@lists.mpich.org`.

| | |
| --- | --- |
| [**GOVERNANCE.md**](https://github.com/pmodels/mpich/blob/main/GOVERNANCE.md) | How decisions get made: the Technical Core Team, the Technical Steering Committee, voting thresholds, current membership, and the public forums — including the weekly development meeting (Thursdays, 9am US Central, announced on `devel@`). |
| [**CODE_OF_CONDUCT.md**](https://github.com/pmodels/mpich/blob/main/CODE_OF_CONDUCT.md) | Contributor Covenant 3.0. Applies to all MPICH community spaces. Report concerns to `tsc@lists.mpich.org`. |
| [**COPYRIGHT**](https://github.com/pmodels/mpich/blob/main/COPYRIGHT) | License terms and the copyright notice that must appear in source listings, plus the government license clause and the list of organizations that have contributed code. |
| [**Contributor Docs**](https://www.mpich.org/documentation/contributor-docs/) | Contributors' License Agreement forms — individual, corporate (limited), and corporate (unlimited). |

Pull requests and long-running design discussions happen on
[GitHub](https://github.com/pmodels/mpich/pulls); day-to-day developer chat happens
on `devel@lists.mpich.org` and the `#mpich-dev` Slack channel (access on request via
`devel@`).

## 💬 Getting Help

All lists require a [subscription](https://www.mpich.org/support/mailing-lists/) before
you can post, and all have public archives.

| List | Use it for |
| --- | --- |
| [`discuss@lists.mpich.org`](https://www.mpich.org/support/mailing-lists/) | Installation and usage questions — the right place for most users |
| [`devel@lists.mpich.org`](https://www.mpich.org/support/mailing-lists/) | Development of MPICH and its derivatives |
| [`announce@lists.mpich.org`](https://www.mpich.org/support/mailing-lists/) | Release announcements only, roughly one message every 1–2 months |

Reproducible bugs are best filed as [GitHub Issues](https://github.com/pmodels/mpich/issues).

## 🔗 Elsewhere

- [mpich.org](https://www.mpich.org/) — project home: news, publications, collaborators
- [Downloads](https://www.mpich.org/downloads/) — release tarballs and release notes
- [wiki.mpich.org](https://wiki.mpich.org/) — the legacy MediaWiki, still the home of the
  [FAQ](http://wiki.mpich.org/mpich/index.php/Frequently_Asked_Questions) and the
  [Hydra process manager guide](http://wiki.mpich.org/mpich/index.php/Using_the_Hydra_Process_Manager)
- [MPI Forum](https://www.mpi-forum.org/) — the MPI standard itself

---

<div align="center">
<sub>MPICH is developed at Argonne National Laboratory with contributions from
partners worldwide. See <a href="https://github.com/pmodels/mpich/blob/main/COPYRIGHT">COPYRIGHT</a>
for full attribution.</sub>
</div>
