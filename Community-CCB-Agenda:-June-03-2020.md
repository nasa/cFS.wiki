# New topics

- REMINDER: When using the code review feature remember to "resolve" comments once your concerns are addressed.
- "conflicts" label: Please remove the label once conflicts are resolved
- Renamed "ready for CCB" labels as "CCB-READY" and "CCB-IGNORE"
  - Would like a better word for "ignore". Concept is to have all CCB related labels start with "CCB-"
> Let's change CCB-IGNORE to CCB-NOT-READY

## Reminders

- Use draft pull request feature as default
- Use "CCB-READY" and "CCB-IGNORE" labels proactively
- How are you using cFS?: <https://form.jotform.com/200561554287052>
- GitHub project board: <https://github.com/orgs/nasa/projects/4> (only accessible to cFS team members)


# Completed Integration Candidate: 2020-05-20

- [cFS Bundle PR #91](https://github.com/nasa/cFS/pull/91)
- [OSAL PR #482](https://github.com/nasa/osal/pull/482)
- [PSP PR #166](https://github.com/nasa/PSP/pull/166)
- [elf2cfetbl PR #44](https://github.com/nasa/osal/pull/44)
- [sch_lab PR #41](https://github.com/nasa/sch_lab/pull/41)
- [sample_lib PR #24](https://github.com/nasa/sample_lib/pull/24)
- [tblCRCTool PR #18](https://github.com/nasa/osal/pull/18)
- [to_lab PR #43](https://github.com/nasa/to_lab/pull/43)
- [cFS-GroundSystem PR #94](https://github.com/nasa/cFS-GroundSystem/pull/94)

# In-Progress Integration Candidate: 2020-05-27

1. [cFS Bundle PR #](https://github.com/nasa/cFS/pull/96)
2. [cFE PR #729](https://github.com/nasa/cFE/pull/729)
3. [OSAL PR #487](https://github.com/nasa/osal/pull/487)
4. [PSP PR #167](https://github.com/nasa/PSP/pull/167)
5. [sample_ap PR #71](https://github.com/nasa/sample_app/pull/71)
6. [to_lab PR #44](https://github.com/nasa/to_lab/pull/44)
7. [cFS-GroundSystem PR #101](https://github.com/nasa/cFS-GroundSystem/pull/101)


# Items to Review

## @jphickey

1. [cFE PR #728](https://github.com/nasa/cFE/pull/728) Fix #724, implement config-based target builds
> Tam requested to hold on this one until she can share their implementation with Joe. She will set up a Teams mtg for later this week. CCB is continuing with review.

### Fast Tracked 

2. CCSDS cleanup
   - [to_lab PR #42](https://github.com/nasa/to_lab/pull/42) Fix #41, remove dependencies on CCSDS types
   - [sample_app PR #69](https://github.com/nasa/sample_app/pull/69) Fix #68, remove references to CCSDS types
   - [cFE PR #725](https://github.com/nasa/cFE/pull/725) Fix #719, remove refs to ccsds data structures
   - [ci_lab #49](https://github.com/nasa/ci_lab/pull/49) Fix #48, remove references to CCSDS types
> Approved

## @CDKnight

3. [OSAL PR #486](https://github.com/nasa/osal/pull/486) Fix #485, Add text to make clear that IDs are non-zero
> Approved - Chris to open new ticket for osal pattern documentation.
4. [sample_app #70](https://github.com/nasa/sample_app/issues/70) sample_table.c -- relocate?
> Recommend fsw/tables as the pattern for example table files. 

## @lbleier-GSFC

## Fast Tracked

5. [cFS PR #94](https://github.com/nasa/cFS/pull/94) Fix #92 - Update lgtm.yml to exclude Ui files
> Leor to look into using GitHub's "release" feature to package UI files.

> In addition: Discussed the idea of a monthly tag-up that focuses on higher level plans and directions. Solid interest in this from the community.

# Invite list
> [P] = Present today

- GSFC

  - Jacob Hageman (cFS Framework Lead)[P]
  - Jonathan Wilmot (cFS Program Manager)
  - Alan Cudmore (cFS Architect)
  - Gerardo Cruz-Ortiz (cFS Management)[P]
  - Dan Knutsen (cFS Developer) [P]
  - Jay Czarnecki (Software Process Imp) [P]
  - Beth Timmons (GSFC Apps)
  - Dwaine Molock (Project Developer)
  - Anhelina Yurkova (cFS Test Automation) [P]
  - Leor Bleier (cFS Developer)[P]
  - Olanrewaju Amoo [P]
  - Yasir Khan [P]
  - Eric Pollack [P]

- JSC

  - Steve Duran (PSP, OSAL Developer)
  - Ron Maglothin (Lunar CATALYST Developer)
  - Allen Brown (AES Developer)
  - Thomas Brain (AES Integration)
  - Tam Ngo AES Lead [P]
  - Carrejo, Daniel Systems
  - Schlesinger, Adam Avionics and Software
  - Thad Flemming 

- ARC

  - Chris Knight (SBN Developer & Research)[P]
  - Joseph (Pat) Castle
  - Michael Scott
  - Craig Pires [P]

- LaRC

  - Chris Thames (Lead/FSW Management)
  - Noah Ryan (Software Developer)

- MSFC

  - Deanna Whitehead
  - Stefanie Justice [P]
  - Lisa Vanderaar (Software lead)

- GRC
  - Joe Hickey (cFS Developer) [P]

- IV&V

  - Matt Grubb (SmallSat baseline, build testing)

- JHU/APL

  - Chris Monaco

- Guest

  - Dave McComas (GSFC)
