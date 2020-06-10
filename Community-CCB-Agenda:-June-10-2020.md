# New topics
- Unit Test logs? When inspecting unit test failures in CI it would be helpful to get more details on failed tests.


## Reminders

- Use draft pull request feature as default
- Use "CCB-READY" and "CCB-IGNORE" labels proactively
- How are you using cFS?: <https://form.jotform.com/200561554287052>
- GitHub project board: <https://github.com/orgs/nasa/projects/4> (only accessible to cFS team members)


# Pending Integration Candidate: 2020-05-27

1. [cFS Bundle PR #96](https://github.com/nasa/cFS/pull/96)
2. [cFE PR #729](https://github.com/nasa/cFE/pull/729)
3. [OSAL PR #487](https://github.com/nasa/osal/pull/487)
4. [PSP PR #167](https://github.com/nasa/PSP/pull/167)
5. [ci_lab PR #50](https://github.com/nasa/ci_lab/pull/50)
6. [sample_ap PR #71](https://github.com/nasa/sample_app/pull/71)
7. [to_lab PR #44](https://github.com/nasa/to_lab/pull/44)
8. [cFS-GroundSystem PR #101](https://github.com/nasa/cFS-GroundSystem/pull/101)


**Still have a unit test failure in sample_app.**
> Discussion: Jake offered to review it shortly after this meeting.

## Fast Tracked
[OSAL PR #495](https://github.com/nasa/osal/pull/495) Fix #493, race condition in idmap api test

# In-Progress Integration Candidate: 2020-06-03 

Will probably combine with this week's contributions.

IC PRs TBD

# Items to Review

## @astrogeco
 
1. [cFS PR #97](https://github.com/nasa/cFS/pull/97) (Community Contribution) Dockerized End-To-End Tests (Proof of Concept) 

## @CDKnight

2. [sample_app PR #73](https://github.com/nasa/sample_app/pull/73) Fix #70, Reorg the table file 
> Approved
3. [to_lab PR #45](https://github.com/nasa/to_lab/pull/45) Fix #32, Make the TO table a proper table
> Approved

## @jphickey

4. [cFE PR #737](https://github.com/nasa/cFE/pull/737)  Fix #734, continue cleanup of SB unit test
> Approved
5. [OSAL PR #492](https://github.com/nasa/osal/pull/492) Fix #491, increase UT assert buffer sizes 
> Approved
6. [OSAL PR #497](https://github.com/nasa/osal/pull/497) Fix #494, add missing stub functions for OSAL API 
> Approved

### Fast Tracked 

7. [OSAL PR #495](https://github.com/nasa/osal/pull/495) Fix #493, race condition in idmap api test (See completed IC above)

## @skliper

8. [cFE PR #726](https://github.com/nasa/cFE/pull/726) (WIP) Fix #711, Separate secondary header access functions 
> More than just the secondary headers now, also header access functions. Jake provided detailed overview.
Q: Changes to other docs? A: Yes, User's Guide. Approved.

# Invite list

## GSFC
> [P] = Present today

  - Jacob Hageman (cFS Framework Lead)[P]
  - Jonathan Wilmot (cFS Program Manager)
  - Alan Cudmore (cFS Architect)[P]
  - Gerardo Cruz-Ortiz (cFS Management)[P]
  - Dan Knutsen (cFS Developer) [P]
  - Jay Czarnecki (Software Process Imp[P]
  - Beth Timmons (GSFC Apps)
  - Dwaine Molock (Project Developer)[P]
  - Anhelina Yurkova (cFS Test Automation)[P]
  - Leor Bleier (cFS Developer)[P]
  - Olanrewaju Amoo [P]
  - Jandlyn Bentley [P]
  - Yasir Khan [P]
  - Eric Pollack [P]


## JSC

  - Steve Duran (PSP, OSAL Developer)
  - Ron Maglothin (Lunar CATALYST Developer)
  - Allen Brown (AES Developer)
  - Thomas Brain (AES Integration)
  - Tam Ngo AES Lead[P]
  - Carrejo, Daniel Systems
  - Schlesinger, Adam Avionics and Software
  - Thad Flemming 

## ARC

  - Chris Knight (SBN Developer & Research)[P]
  - Joseph (Pat) Castle
  - Michael Scott
  - Craig Pires[P]

## LaRC

  - Chris Thames (Lead/FSW Management)
  - Noah Ryan (Software Developer)

## MSFC

  - Deanna Whitehead
  - Stefanie Justice
  - Lisa Vanderaar (Software lead)

## GRC
  - Joe Hickey (cFS Developer) 

## IV&V

  - Matt Grubb (SmallSat baseline, build testing)

## JHU/APL

  - Chris Monaco

## Guests

  - Dave McComas (GSFC)
