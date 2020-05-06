# New topics

- Fast Tracked IC
- Idea: Automatically rebasing open PRs using [Github Actions](https://github.com/cirrus-actions/rebase)

## Reminders

- Use draft pull request feature as default
- Use code owners feature: <https://github.blog/2017-07-06-introducing-code-owners/>

## Relevant Links

- How are you using cFS?: <https://form.jotform.com/200561554287052>
- GitHub project board: <https://github.com/orgs/nasa/projects/4> (only accessible to cFS team members)

# Closed Integration Candidate: 2020-04-15

- cFS Bundle [PR #66](https://github.com/nasa/cFS/pull/)
- cFE [PR #615](https://github.com/nasa/cFE/pull/)
- OSAL [PR #417](https://github.com/nasa/osal/pull/)
- PSP [PR #153](https://github.com/nasa/PSP/pull/)

_Shoutout to Joe and Chris for helping with the conflicts and debugging integration challenges._

# Closed Integration Candidate: FastTrack

Had to remove Joe's big PR from IC-2020-04-22 due to conflicts. We rebased and merged as [OSAL PR #443](https://github.com/nasa/cFE/pull/443)

- [cFS Bundle PR #78](https://github.com/nasa/cFS/pull/78)
- [cFE PR #672](https://github.com/nasa/cFE/pull/672)
- [OSAL PR #444](https://github.com/nasa/osal/pull/444)

# Closed Integration Candidate: 2020-04-22

- [cFS Bundle PR #74](https://github.com/nasa/cFS/pull/74)
- [cFE PR #635](https://github.com/nasa/cFE/pull/649)
- [OSAL PR #440](https://github.com/nasa/osal/pull/440)

  - Removed [OSAL PR #427](https://github.com/nasa/osal/pull/427), now included in [FastTracked IC](https://github.com/nasa/cFE/pull/672)

- [sample_app PR #440](https://github.com/nasa/osal/pull/440)

- [sample_lib PR #22](https://github.com/nasa/sample_lib/pull/22)

- [elf2cfetbl PR #40](https://github.com/nasa/elf2cfetbl/pull/40)

# In-progress Integration Candidate: 2020-04-29
> Tickets will be up by end of week.
- [cFS Bundle PR #TBD](https://github.com/nasa/cFS/pull/)
- [cFE PR #TBD](https://github.com/nasa/cFE/pull/)
- [OSAL PR #TBD](https://github.com/nasa/osal/pull/)
- [sample_app PR #TBD](https://github.com/nasa/osal/pull/TBD)
- [sample_lib PR #TBD](https://github.com/nasa/sample_lib/pull/TBD)
- [elf2cfetbl PR #TBD](https://github.com/nasa/elf2cfetbl/pull/TBD)

# Review PRs:

## cFE

1. [PR #648](https://github.com/nasa/cFE/pull/648) Fix #559, Resolve doxygen warnings
> Approved. Will open new tickets for LaTeX mission docs and missing function documentation.
2. [PR #653](https://github.com/nasa/cFE/pull/653) Fix #411, rework exception handling in CFE
> Approved (also was covered in the special topic discussion on 4/30/20).
3. [PR #660](https://github.com/nasa/cFE/pull/660) Fix #583, ES start table
> Agreed with concept; review again at CCB after 
4. [PR #662](https://github.com/nasa/cFE/pull/662) Fix #488, Remove compiler added padding in tlm packets
> This will conflict with some 6.8 changes - this will need be addressed (see related discussion on #678).
5. [PR #668](https://github.com/nasa/cFE/pull/668) Fix #551, Remove duplicate CFE_TIME_Local1HzISR prototype
> Approved
6. [PR #669](https://github.com/nasa/cFE/pull/669) Fix #661 - TBL events update
> Approved
7. [PR #670](https://github.com/nasa/cFE/pull/670) Fix #519, Deprecate CFS/FS time conversion APIs
> Approved

> ADDED:[PR #671](https://github.com/nasa/cFE/pull/671) Fix #275, ES comment cleanup. Approved.

> ADDED:[PR #674](https://github.com/nasa/cFE/pull/674) Fix #618, stubs must not depend on real msgid implementation #674. Approved.

> ADDED:[PR #677](https://github.com/nasa/cFE/pull/677) Fix #676, reference to deprecated CFE_SPACECRAFT_ID #677. Approved.

> ADDED:[PR #678](https://github.com/nasa/cFE/pull/678)  Fix #666, alignment of CMD/TLM message definitions #678. Approved

## OSAL

8. [PR #441](https://github.com/nasa/osal/pull/441) Fix #435, fix string manipulations to avoid warnings
> Approved.

> ADDED:[PR #437](https://github.com/nasa/osal/pull/44646) Fix #437, Add new API for obtaining exception task ID #446. Approved.

## PSP

9. [PR #159](https://github.com/nasa/PSP/pull/159) Fix #158, Implement exception storage in PSP #159
> Had special session on this on 4/30. Alan Cudmore to review this week.

## ci_lab

10. [PR #46](https://github.com/nasa/ci_lab/pull/46) Fix #45, Opaque CFE_SB_MsgId_t values
> Approved

## sch_lab

11. [PR #38](https://github.com/nasa/sch_lab/pull/38) Fix #37, Opaque CFE_SB_MsgId_t values
> Approved

## to_lab

12. [PR #29](https://github.com/nasa/to_lab/pull/29) Fix #28, Opaque CFE_SB_MsgId_t values
> Approved

## sample_app

13. [PR #54](https://github.com/nasa/sample_app/pull/54) Fix #53, Opaque CFE_SB_MsgId_t values
> Approved

14. [PR #58](https://github.com/nasa/sample_app/pull/58) Fix #45, Refactor to implement command and utility functions in separate files
> Approved

## sample_lib

No new Items

## elf2cfetbl

No new Items

## cFS-GroundSystem

15. [PR #84](https://github.com/nasa/cFS-GroundSystem/pull/84) Fix #83, Add event type and ID to message
> Approved

## cFS Bundle

16. [PR #80](https://github.com/nasa/cFS/pull/80) Fix #79, Add sleep after script to avoid truncated log
> Approved

# Invite list

- GSFC

  - Jacob Hageman (cFS Framework Lead) [present]
  - Jonathan Wilmot (cFS Program Manager) [present]
  - Alan Cudmore (cFS Architect) [present]
  - Gerardo Cruz-Ortiz (cFS Management) [present]
  - Dan Knutsen (cFS Developer) [present]
  - Jay Czarnecki (Software Process Imp) [present]
  - Beth Timmons (GSFC Apps) [present]
  - Dwaine Molock (Project Developer)
  - Anhelina Yurkova (cFS Test Automation)
  - Leor Bleier (cFS Developer)[present]
  - Yasir Khan [present]
  - Eric Pollack [present]

- JSC

  - Steve Duran (PSP, OSAL Developer)
  - Ron Maglothin (Lunar CATALYST Developer)
  - Allen Brown (AES Developer)
  - Thomas Brain (AES Integration)
  - Tam Ngo AES Lead
  - Carrejo, Daniel Systems
  - Schlesinger, Adam Avionics and Software
  - Thad Flemming
  - Jonathan Brandenburg [present]

- ARC

  - Chris Knight (SBN Developer & Research) [present]
  - Joseph (Pat) Castle
  - Michael Scott
  - Craig Pires

- LaRC

  - Chris Thames (Lead/FSW Management)
  - Noah Ryan (Software Developer)

- MSFC

  - Deanna Whitehead
  - Stefanie Justice
  - Lisa Vanderaar (Software lead)

- GRC

  - Joe Hickey (cFS Developer) [present]

- IV&V

  - Matt Grubb (SmallSat baseline, build testing)

- JHU/APL

  - Chris Monaco

- Guest

  - Dave McComas (GSFC)
