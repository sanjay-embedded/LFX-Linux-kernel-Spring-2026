---
layout: default
title: "From Embedded Linux to Kernel Contributor"
---

# From Embedded Linux to Kernel Contributor

## My Linux Kernel Mentorship Journey — LFX Spring 2026

**Sanjay Chitroda**  
**Mentorship:** 1 March 2026 – 31 August 2026  
**Status:** Graduated  
**Primary subsystem:** Industrial I/O (IIO)  
**Mentors:** Shuah Khan & Brigham Campbell

> **Official listing:** this blog is hosted on the Linux Kernel Mentorship Program's mentee blogs page, where my mentor highlighted it: [LKMP Mentee Blogs](https://wiki.linuxfoundation.org/lkmp/lkmp_mentee_blogs).

### Before → Mentorship → After

```text
┌───────────────────────────────┐
│       BEFORE MENTORSHIP       │
│                               │
│ Embedded Linux / BSP          │
│ Device Drivers / Multimedia   │
│ Product Development           │
│ Yocto Project                 │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│          MENTORSHIP           │
│                               │
│ LFX Linux Kernel Mentorship   │
│ Industrial I/O (IIO)          │
│ Upstream Development          │
│ Review / Mailing List         │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│        AFTER MENTORSHIP       │
│                               │
│ Independent Linux Kernel      │
│ Contributor                   │
│ Review + Development          │
│ Continued Upstream Work       │
└───────────────────────────────┘
```

---

## The journey

I entered the LFX mentorship with 8+ years of Embedded Linux experience, including BSP development, Linux device drivers, multimedia systems, the Yocto Project and Linux kernel development in product environments.

I was already an upstream contributor through work in the Yocto Project. The specific transition I wanted to make through LFX was deeper and more sustained participation in the **upstream Linux kernel community**: working within a subsystem, submitting changes through the mailing-list workflow, responding to reviews, following linux-next and understanding how changes reach mainline.

The mentorship focused on the **Industrial I/O (IIO)** subsystem and gave me a structured opportunity to make that transition through real kernel contributions.

## Why I joined

Working with the Linux kernel in a product environment and contributing to the upstream kernel are closely related, but the engineering priorities are not identical.

Product development often starts with a platform requirement, a feature or a problem that needs to be solved. Upstream development adds another question:

> **Is this change the right long-term change for the subsystem?**

That means considering architecture, existing kernel patterns, resource ownership, lifecycle, reviewability, maintainability and the expectations of the maintainers who will carry the code forward.

I joined LFX to develop that upstream perspective through actual contributions and community review rather than only through documentation or isolated experimentation.

## What I worked on

My primary area was IIO driver modernization and maintenance. The work included:

- `devm_*` and devres-based resource management
- `cleanup.h`, including `__free` and `guard()` patterns
- `dev_err_probe()` adoption
- Error-path and driver-lifecycle improvements
- Resource ownership and teardown considerations
- HID-IIO infrastructure and cross-driver modernization
- Maintainer and review metadata
- Small cleanups that prepared drivers for current kernel practices

A recurring theme was **modernizing drivers in line with current kernel patterns as preventive maintenance**. The goal was not to wait for a reported bug and then repair it. Many changes were intended to reduce unnecessary lifetime, cleanup and error-path complexity and avoid potential failures or bugs before they become user-visible problems.

## What code review taught me

The review process became one of the most valuable parts of the mentorship. Review was not simply about correcting lines of code; it could change the scope, structure or architecture of a patch series.

One example was the HID-IIO work. What started as driver modernization grew into a large series and reached 36 patches before review-driven restructuring separated common infrastructure from driver-specific conversions.

That experience changed how I approached patch series. Related changes do not necessarily belong in one series simply because they can be implemented together. The series should also make sense to a reviewer and leave logical, maintainable changes behind.

Another important lesson came from driver lifecycle work. Changes involving resource management or device exposure require reasoning about **ownership, teardown ordering and what another execution context can observe**, rather than simply replacing one API with another.

> **Before mentorship, I thought a good patch was primarily about fixing the code. After mentorship, I realized a good upstream patch is also about making the change easy to review, maintain and integrate.**

That became one of the most important changes in my engineering approach.

### Most memorable review comment

> **“The rule of thumb is one logical change per patch.”**

This guidance stayed with me because logical patches are easier to review, easier to maintain, easier to understand and easier to bisect if a regression appears later.

## First series, not first patch

Rather than my first accepted patch, I remember my first multi-patch series spanning multiple subsystems. The series was not accepted as-is. However, the constructive review comments and guidance from reviewers ultimately shaped the direction of my six-month journey and helped me find the subsystem where I could make the most impact.

That experience was important because it changed how I viewed an unsuccessful first attempt. A series that is not accepted is not necessarily wasted effort when review reveals a better direction and teaches you how the community expects changes to be structured.

## Representative contributions

Rather than listing every patch, the following examples represent the different types of engineering lessons I gained.

### Driver modernization and subsystem maintenance

The `mma8452` and ADXL3xx work provided focused examples of driver modernization, including `dev_err_probe()`, devm-managed resources and error-path improvements.

These changes reinforced that small patches can still require careful reasoning about probe failures, resource lifetime and kernel conventions.

The work also included `MAINTAINERS` updates, which reinforced that upstream contribution involves sustainable ownership and review coverage, not only code changes.

### HID-IIO lifecycle and concurrency

The HID-IIO work went beyond mechanical cleanup. Several drivers required changes to avoid races between callback setup and device exposure.

This highlighted an important principle: **API ordering can be part of correctness**. A device should not become externally visible while the state required for its callbacks or operation is still being established.

## Contribution snapshot

| Area | Result |
|---|---|
| Program | LFX Linux Kernel Mentorship — Spring 2026 |
| Duration | 1 March 2026 – 31 August 2026 |
| Status | Graduated |
| Primary subsystem | Industrial I/O (IIO) |
| Mainline | **20 accepted commits** |
| linux-next | **27 additional commits** |
| Total contributions | **47** |
| Main focus | Driver modernization, resource management, error handling and lifecycle improvements |
| Development model | Submission → review → revision → linux-next → mainline |

These figures are the totals at the end of the mentorship, as recorded in the [final report](https://github.com/sanjay-embedded/LFX-Linux-kernel-Spring-2026/blob/master/submission/final-report.md). Commits in linux-next continue to move into mainline, so the live git logs under [Explore the work](#explore-the-work) are always the current source of truth.

The numbers provide a useful measure of activity, but the larger outcome was learning how to develop changes with upstream review and long-term maintenance in mind.

## Validation and workflow

The validation approach depended on the type of change and available hardware.

Many of the contributions focused on driver modernization, resource management and lifecycle improvements. Validation therefore relied on a combination of kernel builds, warning analysis, source-level review and careful reasoning about probe, remove and error paths.

Dedicated hardware was not available for every driver, so compilation, static analysis and review were used to increase confidence in the changes, while avoiding claims of hardware validation where none was performed.

The workflow commonly involved:

- Kernel builds with warning checks (`W=1`)
- `checkpatch.pl`
- Review of probe, remove and error paths
- `lore.kernel.org` for patch discussions and review history
- linux-next tracking before mainline integration
- `git`, `b4`, `cscope` and standard patch-series workflow
- Sashiko-reported issues and review feedback where applicable

The most important lesson was to match validation to the actual claim being made by a patch and to be explicit about what was and was not tested.

## What I learned

### From my mentors

Weekly discussions with Shuah Khan and guidance from Brigham Campbell helped me better understand how the Linux kernel community operates beyond the code itself.

The mentorship provided practical guidance on upstream workflows, review etiquette, testing expectations, patch management and long-term contribution strategies. It also reinforced the importance of consistency, patience and continuous participation in the community.

### From fellow mentees

Fellow mentees provided **motivation and accountability** throughout the program. Seeing others share progress, discuss review feedback and continue contributing helped maintain momentum during longer review cycles.

### From the Linux kernel community

The Linux kernel community reinforced the importance of **constructive feedback and maintainability over cleverness**.

A patch is valued not only for what it achieves, but also for how understandable, reviewable and maintainable it remains for future contributors. Reading other contributors' patches, following mailing-list discussions and seeing how maintainers evaluate changes provided a broader view of what sustainable upstream development means.

## Lessons from weekly mentorship discussions

The meeting discussions repeatedly returned to a few practical principles:

- **Start contributing before you feel ready.** Waiting for perfect knowledge delays the experience that produces that knowledge.
- **One logical change per patch.** Clear boundaries make changes easier to review, maintain and bisect.
- **Review and testing are contributions.** Being able to reproduce, validate and explain a change is part of upstream engineering.
- **Understand the development cycle.** linux-next, subsystem trees and merge windows determine how changes move toward mainline.
- **Process matters.** Commit messages, tags, email threading, review etiquette and waiting for community feedback are all part of the contribution workflow.
- **Modernize proactively.** Bringing drivers in line with current kernel practices can reduce complexity and potential future failure paths instead of waiting for a specific bug to appear.

## What changed for me

### Before mentorship

I approached Linux kernel development primarily from an Embedded Linux and product-development perspective. I had kernel experience and upstream Yocto experience, but the kernel community was not yet a sustained part of my development workflow.

### During mentorship

I worked inside an upstream subsystem, followed its development tree, submitted patches to the mailing list, responded to review, reworked patch series and tracked changes through linux-next and mainline.

### After mentorship

I graduated from the program and continue as an **independent Linux kernel contributor**, with IIO as an area where I keep developing subsystem knowledge, reviewing patches and contributing improvements beyond the formal mentorship period.

The transition is therefore not simply:

```text
More accepted patches
```

It is:

```text
Embedded Linux / product development
              ↓
Understanding upstream kernel expectations
              ↓
Review-driven subsystem development
              ↓
Independent Linux kernel contribution
```

## A practical guide for future contributors

During this journey, I also created a reusable guide for people interested in contributing to the Linux kernel with or without an LFX mentorship:

**[Kernel Upstream Contribution Guide](https://github.com/sanjay-embedded/oss-guide/blob/master/kernel-upstream.rst)**

The guide collects practical steps, tools and workflow that I found useful while learning how to participate in upstream kernel development.

## Tips for future mentees

If I were starting the mentorship again, I would keep these points in mind:

1. **Understand the subsystem before trying to understand every API.**
2. **Start small, but choose changes that teach you something about the subsystem.**
3. **Read review discussions carefully.** The reasoning behind a requested change can be more valuable than the code change itself.
4. **Do not measure progress only by patch count.** Understanding why a patch is accepted, rejected or restructured matters more.
5. **Follow the development trees.** linux-next and mainline provide context that individual patches cannot.
6. **Learn from other contributors.** The mailing list is both a review system and a large technical knowledge base.
7. **Think beyond today's bug.** Modernizing code according to current kernel practices can remove complexity and reduce potential future failures.

## What's next

The mentorship is a milestone, not an endpoint. I plan to continue contributing to IIO, participate more actively in upstream review and expand my Linux kernel development experience into other areas.

The most important outcome is the change in how I approach kernel work: from primarily solving a product or code problem to thinking about the **quality, reviewability, maintainability and long-term integration of the upstream change**.

## Thank you

Thank you to my mentors, Shuah Khan and Brigham Campbell, for their weekly guidance and patient feedback; to the IIO maintainers and reviewers who took the time to review my patches; to my fellow mentees for the accountability; and to the Linux Foundation for running the program.

---

## Explore the work

**Program outcome**

- [LKMP Mentee Blogs (official listing, this blog highlighted by my mentor)](https://wiki.linuxfoundation.org/lkmp/lkmp_mentee_blogs)
- [Final report](https://github.com/sanjay-embedded/LFX-Linux-kernel-Spring-2026/blob/master/submission/final-report.md)

**Upstream commits (live)**

- [Linux kernel (mainline) contributions](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=author&q=sanjay+chitroda)
- [linux-next contributions](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/log/?qt=author&q=sanjay+chitroda)
- [Patch series](https://github.com/sanjay-embedded/LFX-Linux-kernel-Spring-2026/tree/master/patch-series)

**Process and growth**

- [LFX Mentorship repository](https://github.com/sanjay-embedded/LFX-Linux-kernel-Spring-2026)
- [Mentorship milestones](https://github.com/sanjay-embedded/LFX-Linux-kernel-Spring-2026/blob/master/mentorship-milestones.md)
- [Mentorship growth](https://github.com/sanjay-embedded/LFX-Linux-kernel-Spring-2026/blob/master/mentorship-growth.md)
- [Upstream review process](https://github.com/sanjay-embedded/LFX-Linux-kernel-Spring-2026/blob/master/upstream-review-process.md)
