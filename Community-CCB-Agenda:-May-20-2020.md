# New topics

- IDEA: organize CCB discussion topics based on person who submitted Issue or PR
  - Let that person control the screen and code review at their own pace
  - Minimize back and forth between "presenters"
> Decided to try this for a while to see how it we like it. Gerardo will organize agendas to facilitate that.
- IDEA: Keep drafts as multiple commits
  - Work in public early and commit often
  - Make reviews and subsequent changes more transparent. 
  - Remove draft marking when redy for CCB
  - Squash after CCB approval using the github button
- Gateway Priority Changes

## Reminders

- Use draft pull request feature as default
- Use "Ready for CCB" and "Not Ready" labels proactively
- Use code owners feature: <https://github.blog/2017-07-06-introducing-code-owners/>

## Relevant Links

- How are you using cFS?: <https://form.jotform.com/200561554287052>
- GitHub project board: <https://github.com/orgs/nasa/projects/4> (only accessible to cFS team members)

# Completed Integration Candidate: COMBINED 2020-04-29 and 2020-05-06

- [cFS Bundle PR #83](https://github.com/nasa/cFS/pull/83)
- [cFE PR #692](https://github.com/nasa/cFE/pull/692)
- [osal PR #458](https://github.com/nasa/osal/pull/458)
- [PSP PR #160](https://github.com/nasa/psp/pull/160)
- [ci_lab PR #47](https://github.com/nasa/ci_lab/pull/47)
- [sch_lab PR #39](https://github.com/nasa/sch_lab/pull/39)
- [sample_app PR #63](https://github.com/nasa/sample_app/pull/63)
- [to_lab PR #38](https://github.com/nasa/to_lab/pull/38)
- [elf2cfetbl PR #41](https://github.com/nasa/elf2cfetbl/pull/41)
- [cFS-GroundSystem PR #86](https://github.com/nasa/cFS-GroundSystem/pull/86)

# In-Progress Integration Candidate: 2020-05-13

- [cFS Bundle PR #87](https://github.com/nasa/cFS/pull/87)
- [cFE PR #712](https://github.com/nasa/cFE/pull/712)
- [osal PR #477](https://github.com/nasa/osal/pull/477)
- [to_lab PR #39](https://github.com/nasa/to_lab/pull/39)
- [cFS-GroundSystem #90](https://github.com/nasa/cFS-GroundSystem/pull/90)

Need to fix 
- @jphickey, [cFE PR#691](https://github.com/nasa/cFE/pull/691)


# Items to Review

## cFE
1. [PR #708](https://github.com/nasa/cFE/pull/708) Fix #707, Resolve highest MsgID of 0xFFFF bug 
> Decided to take this to a separate splinter group discussion.
2. [PR #709](https://github.com/nasa/cFE/pull/709) Fix #706, Add location to push CTF scripts and plugins
> Approved - move to standalone repo.
3. [Issue #554](https://github.com/nasa/cFE/issues/554) Provide configurable/customizable message abstraction layer
> deferred

## OSAL
   
4. [PR #451](https://github.com/nasa/osal/pull/451) Fix #447, Resolve doxygen warnings
> Approved
5. [PR #461](https://github.com/nasa/osal/pull/461) Fix #367, 453, 456, 460, Deprecate OS_VolumeTable and other fixes
> Approved
6. [PR #463](https://github.com/nasa/osal/pull/463) Fix #454, Better error translation on statvfs()
> Approved
7. [PR #464](https://github.com/nasa/osal/pull/464) Fix #455, correct length of device_name in filesys
> Approved
8. [PR #465](https://github.com/nasa/osal/pull/465) Fix #457, provide BSP shutdown handler
> Approved
9. [PR #466](https://github.com/nasa/osal/pull/466) Fix #459, dynamically create RAM disk devices on RTEMS
> Approved  
10. [PR #468](https://github.com/nasa/osal/pull/468) Fix #450, add external source directory for OS/BSP
> Approved
11. [PR #469](https://github.com/nasa/osal/pull/469) Fix #293, Expand API for object queries
> Approved
12. [PR #472](https://github.com/nasa/osal/pull/472) Fix #470, Binary sem task delete issues
> Approved
13. [PR #475](https://github.com/nasa/osal/pull/475) Fix #474, Add timecb global mutex
> Approved
14. [PR #478](https://github.com/nasa/osal/pull/478) Fix #476, add global lock/unlock wrapper 
> Approved
Added: [PR #467] (https://github.com/nasa/osal/pull/467) Fix #449, Rename BSPs to be generic #467
> APPROVED, needs to be merged on top of related PRs

## PSP

15. [PR #163](https://github.com/nasa/PSP/pull/163) Fix #161, remove OS_VolumeTable



## ci_lab

No new Items



## sch_lab

No new Items

## sample_app

No new Items

## sample_lib

No new Items

## to_lab

No new Items

## elf2cfetbl

No new Items

## cFS-GroundSystem

16. [PR #87](https://github.com/nasa/cFS-GroundSystem/pull/87) Fix #75, Convert a Guide-Loading-Tables.txt file to markdown



## cFS Bundle

17. [PR #85](https://github.com/nasa/cFS/pull/85) Fix #84, Add GIT SHA


# Invite list

- GSFC

  - Jacob Hageman (cFS Framework Lead)[P]
  - Jonathan Wilmot (cFS Program Manager)[P]
  - Alan Cudmore (cFS Architect)[P]
  - Gerardo Cruz-Ortiz (cFS Management)
  - Dan Knutsen (cFS Developer) [P]
  - Jay Czarnecki (Software Process Imp) [P]
  - Beth Timmons (GSFC Apps)[P]
  - Dwaine Molock (Project Developer)
  - Anhelina Yurkova (cFS Test Automation)
  - Leor Bleier (cFS Developer)[P]

- JSC

  - Steve Duran (PSP, OSAL Developer)
  - Ron Maglothin (Lunar CATALYST Developer)
  - Allen Brown (AES Developer)
  - Thomas Brain (AES Integration)
  - Tam Ngo AES Lead
  - Carrejo, Daniel Systems
  - Schlesinger, Adam Avionics and Software
  - Thad Flemming [P]

- ARC

  - Chris Knight (SBN Developer & Research)
  - Joseph (Pat) Castle
  - Michael Scott
  - Craig Pires

- LaRC

  - Chris Thames (Lead/FSW Management)[P]
  - Noah Ryan (Software Developer)

- MSFC

  - Deanna Whitehead
  - Stefanie Justice
  - Lisa Vanderaar (Software lead)

- GRC
  - Joe Hickey (cFS Developer) [P]

- IV&V

  - Matt Grubb (SmallSat baseline, build testing)

- JHU/APL

  - Chris Monaco

- Guest

  - Dave McComas (GSFC)
