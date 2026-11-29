# Progress

## Current Status

| Item | Value |
|------|-------|
| Current module | Module 01 - Windows Server Environment Preparation |
| Current step | 01.1 - Inventory of the existing Windows Server VM |
| Last completed task | 00.4 - `.gitignore` and keeping secrets out of the repository (Module 00 completed) |
| Current task | Check the version, edition and resources of the existing Windows Server VM |
| GUI configuration status | Not started |
| PowerShell configuration status | Not started |
| Verification results | Pending |
| Documentation status | Not started |
| Last updated | 2026-11-29 |

## Completed Tasks

| Date | Module / Step | Task | Notes |
|------|---------------|------|-------|
| 2026-11-26 | 00.1 | Repository, commit, branch and Pull Request basics | Initial documentation reviewed and merged by the learner via PR #1 (GitHub web GUI). Concepts confirmed as understood. |
| 2026-11-27 | 00.2 | Cloning the repository locally | GUI: GitHub Desktop clone to `D:\Repos`. PowerShell: `git clone` to a test folder, verified with `git status`, `git remote -v`, `git log`. See [module notes](docs/modules/00-github-and-project-organisation.md). |
| 2026-11-27 | 00.3 | Editing, committing and pushing a change | GUI: PR #4 (GitHub Desktop). PowerShell: PR #5 (`git switch`, `add`, `commit`, `push`). Resolved a GH007 email privacy error. See [module notes](docs/modules/00-github-and-project-organisation.md). |
| 2026-11-29 | 00.4 | `.gitignore` and keeping secrets out of the repository | GUI: ignored `.env` file not listed in GitHub Desktop. PowerShell: `git status --ignored`, `git check-ignore -v`. Test files removed. Module 00 completed. |

## Outstanding Questions

- Windows Server version and edition of the existing VM.
- VLAN and IP addressing plan for the lab.
- Domain name for the lab.

## Planned Topics (requested by the learner)

- Extra practice of the Git workflow (branch, commit, push, Pull Request) later in the course.
- At the end of the course: how to keep a personal email address private on GitHub and elsewhere (commit email, account settings, history, screenshots).

## Unresolved Technical Issues

- None.

## Next Planned Task

Step 01.2 - Proxmox VM review (CPU type, RAM, disks, VirtIO drivers, QEMU Guest Agent).
