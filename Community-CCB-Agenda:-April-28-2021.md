# Announcements

- Last item for cFE Code Review ongoing this week! Participate on github: [search for "CFS-"](https://github.com/nasa/cFE/pulls?q=is%3Apr+is%3Aopen+CFS-) under pull requests to find the current open review. See for example [CFS-43](https://github.com/nasa/cFE/pull/1420)
- Picking Nits: Please remember to add dependencies to your PRs in the "additional context" section. If to be fancy, you can use [zenhub plugin's](https://www.zenhub.com/extension) "blocker" [feature](https://help.zenhub.com/support/solutions/articles/43000010349-create-github-issue-dependencies). See screenshot below.

***

![Zenhub Blockers UI](/nasa/cFS/wiki/ZenHub_Blockers_Button.png)
*** 

# Integration Candidate

IC:2021-04-27 [cfs bundle PR #250](https://github.com/nasa/cFS/pull/250)

Includes:
[osal PR #975](https://github.com/nasa/osal/pull/975)
[cfe PR #1431](https://github.com/nasa/cFE/pull/1431)


IC:2021-04-20 [cfs bundle PR #248](https://github.com/nasa/cFS/pull/248)
*Merged on 2021-04-22*


# Items for Discussion


## @zanzaben

[cFE PR #1414](https://github.com/nasa/cfe/issues/1414)  Fix #1297 fs header functional tests
> Approved

[cFE PR #1415](https://github.com/nasa/cfe/pull/1415) Fix #1298, add Current Time Functional Test
> Approved with changes. From ticket: 1) Race condition with the equality comparision, 2) "slop factor", 3) Use osal function to get difference between two times and check the difference in the nano or subseconds

[cFE PR #1418](https://github.com/nasa/cfe/issues/1418) Fix #810, add ES CDS Functional test
> Approved with changes. From ticket:
- Simple "success" cases
- Only a starting point. More tests coming
- Does not exercise the "rebuild" case. Need to do both
- Need to let operator know what half of this is being tested
- We have a command that does "delete CDS" do we want to put this in the public API?
Write three new issues for the remaining work from #810.


## @jphickey


[cFE PR #973](https://github.com/nasa/osal/issues/973) Fix #964, UtPrintx function
> Approved

[cFE PR #1429](https://github.com/nasa/cfe/issues/1429) Fix #1336, function block comments
> Approved with changes. From ticket:
all comments, some hand edits to docs
Is there a way to "tell at a glance" what corresponds to public APIs? -> Yes, the file naming pattern and where the header file lives
Missing some parameters but we will add those in a separate issue

[sample_app PR #144](https://github.com/nasa/sample_app/issues/144) *Revisiting* Fix #55, add timeout to SB receive
> Deferred to future CCB

[osal PR #972](https://github.com/nasa/osal/issues/972) Fix #970, update documentation for read/write *FastTrack-Merged*

[cFE PR #1290](https://github.com/nasa/cfe/issues/1290) Fix #1287, split interface and implementation modules *FastTrack-Merged*

[osal PR #976](https://github.com/nasa/osal/pull/976) Fix #960, add socket shutdown implementation
> Added in meeting. Approved.



# Invite list

> [P] = Present today (16)

## NASA-GSFC

- Jacob Hageman (cFS Framework Lead) [P]
- Jonathan Wilmot (cFS Program Manager)
- Alan Cudmore (cFS Architect) [P]
- Gerardo Cruz-Ortiz (cFS Management) [P]
- Dan Knutsen (cFS Developer) [P]
- Jay Czarnecki (Software Process Imp)
- Beth Timmons (GSFC Apps)
- Dwaine Molock (Project Developer)
- Joe Hickey(@jphickey), cFS Developer [P]
- Anhelina Yurkova (cFS Test Automation) [P]
- Olanrewaju Amoo [P]
- Steven Seeger
- Alex Campbell
- Eric Pollack
- Ariel Adams [P]
- Alex Campbell [P]
- Alan Gibson [P]
- Emily Anderson [P]
- Rhonda Whitelocke (Code 372)
- Elaine Gunter (Code 372) [P]

## NASA-JSC

- Steve Duran, PSP and OSAL Developer
- Ron Maglothin, Lunar CATALYST Developer
- Allen Brown, AES Developer
- Thomas Brain, AES Integration
- Tam Ngo, AES Lead
- Carrejo, Daniel Systems
- Schlesinger, Adam Avionics and Software
- Thad Fleming
- Jonatahn Brandenburg [P]

## NASA-ARC

- Chris Knight(@CDKnight), SBN Developer & Researcher
- Joseph (Pat) Castle
- Michael Scott
- Craig Pires

## LaRC

- Chris Thames, Lead/FSW Management
- Noah Ryan, Software Developer

## MSFC

- Deanna Whitehead
- Stefanie Justice
- Lisa Vanderaar, Software lead

## IV&V

- Matt Grubb, SmallSat baseline and build testing [P]

## JHU-APL

- Chris Monaco

## Guests

- Dave McComas, NASA-GSFC Emeritus
