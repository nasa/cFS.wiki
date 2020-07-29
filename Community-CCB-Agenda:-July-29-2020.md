# Discussion topics

- Milestones: Should we rename cFE 7.0, osal 5.2, and other milestones as cFS-Caleum? 
> Would want to maintain the ability to mark major/minor. Decided to keep as-is - we just need to keep up-to-date and consistent, and up-front is better.
- `main` branch is now the default (and is protected). We'll keep `master` branch around for another month or so. Remember to update your forks.
> Request for a short how-to write-up. Gerardo will draft one.
- "fix" keyword implies there's something broken (ie. a bug). Can we switch to using "close" or any other one of the [GitHub KeyWords](https://help.github.com/en/enterprise/2.16/user/github/managing-your-work-on-github/closing-issues-using-keywords)
  - This can help with automation for creating documentation
- GitHub approvals: try to get at least two relevant approvers. 
  - Who wants to volunteer to be on the approver list?
  - Expectations: Provide code reviews within one business day of being tagged?
> Discuss more in the Thursday meeting. Suggestion: include recommended reviewers on the wiki page. There is a way for git to notify you (as a review) of you current items for review.

## Completed Integration Candidate: 2020-06-24

FINALLY merged!

1. [cFS PR #108](https://github.com/nasa/cFS/pull/108)
2. [cFE PR #765](https://github.com/nasa/cFE/pull/765)
3. [osal PR #535](https://github.com/nasa/osal/pull/529)
4. [PSP PR #176](https://github.com/nasa/PSP/pull/176)
5. [elf2cfetbl PR #47](https://github.com/nasa/elf2cfetbl/pull/47)
6. [cFS-GroundSystem PR #109](https://github.com/nasa/cFS-GroundSystem/pull/109)

# Tickets for Discussion

## @skliper

1. [cFS #117](https://github.com/nasa/cFS/pull/117) Fix #116, Add UT failures to CI log, *Fast-Tracked*
> Approved
2. [cFS #118](https://github.com/nasa/cFS/pull/118) Fix #92, LGTM exclude generated files *Fast-Tracked*
> Approved
3. [cFS-GroundSystem #117](https://github.com/nasa/cFS-GroundSystem/pull/117) Fix #99, Guide format fix *Fast-Tracked*
> Approved
4. [cFS-GroundSystem #119](https://github.com/nasa/cFS-GroundSystem/pull/119) Fix #118, Resolve LGTM warnings, *Fast-Tracked*
> Approved
5. [sample_app #82](https://github.com/nasa/sample_app/pull/82) Fix #81, Install unit test, *Fast-Tracked*
> Approved.
6. [sample_lib #27](https://github.com/nasa/sample_lib/pull/27) Fix #26, Install unit test, *Fast-Tracked*
> Approved.
7. [sch_lab #45](https://github.com/nasa/sch_lab/pull/45) Fix #44, Update table comments/instructions, *Fast-Tracked*
> Approved.
8. [to_lab #51](https://github.com/nasa/to_lab/pull/51) Fix #50, Mark end of valid MsgId subscription, *Fast-Tracked*
> Approved.

## @jphickey 

9. [cFE #786](https://github.com/nasa/cFE/pull/786) Fix #785, update vxworks 6.9 example toolchain, *Fast-Tracked*
> Approved.

10. [cFE #779](https://github.com/nasa/cFE/pull/779) Fix #778, add cfe assert and example lib
> Approved. 

11. [cFE #174] https://github.com/nasa/PSP/pull/174) Fix #168, PSP coverage unit test
> Added in meeting. Approved.

## @CDKNIGHT

11. [cFE #784](https://github.com/nasa/cFE/pull/784) fix #759 - deprecates GetLastSenderId()
> Approved with one suggested change

12. [cFE #783](https://github.com/nasa/cFE/issues/783) ES - command to load a new application, commands to load/unload/reload libraries
> Keeping open, will include in 7.0 scope discussions.

# Invite list

## GSFC
>  [P] = Present today
  
  - Jacob Hageman (cFS Framework Lead) [P]
  - Jonathan Wilmot (cFS Program Manager) 
  - Alan Cudmore (cFS Architect) [P]
  - Gerardo Cruz-Ortiz (cFS Management) [P]
  - Dan Knutsen (cFS Developer) [P]  
  - Jay Czarnecki (Software Process Imp [P] 
  - Beth Timmons (GSFC Apps) [P] 
  - Dwaine Molock (Project Developer) [P]
  - Anhelina Yurkova (cFS Test Automation) 
  - Leor Bleier (cFS Developer)
  - Olanrewaju Amoo [P]
  - Jandlyn Bentley [P]
  - Yasir Khan [P] 
  - Eric Pollack [P]
  - Jandlyn Bentley 
  - Garrett Faucher [P]

## JSC

  - Steve Duran (PSP, OSAL Developer)
  - Ron Maglothin (Lunar CATALYST Developer)
  - Allen Brown (AES Developer)
  - Thomas Brain (AES Integration)
  - Tam Ngo AES Lead
  - Carrejo, Daniel Systems
  - Schlesinger, Adam Avionics and Software
  - Thad Flemming 

## ARC

  - Chris Knight (SBN Developer & Research)[P] 
  - Joseph (Pat) Castle
  - Michael Scott
  - Craig Pires

## LaRC

  - Chris Thames (Lead/FSW Management)
  - Noah Ryan (Software Developer)

## MSFC

  - Deanna Whitehead
  - Stefanie Justice
  - Lisa Vanderaar (Software lead)

## GRC
  - Joe Hickey (cFS Developer)[P]  

## IV&V

  - Matt Grubb (SmallSat baseline, build testing)

## JHU/APL

  - Chris Monaco

## Guests

  - Dave McComas (GSFC)
