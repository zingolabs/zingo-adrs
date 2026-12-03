# Releases are promoted betas, and fixes travel on release lines

## Status

accepted

## Context

zingo-mobile ships two channels from one commit: prod ("Zingo") and beta
("Zingo Beta"). Both have been cut from the head of `dev`. A fix for
production waited for everything else on `dev`, and everything on `dev`
shipped with it. On 2026-12-03 production was `zingo-3.0.0-324`, cut on
2026-10-31, eleven betas had shipped since, and `dev` was 84 merges ahead.

The `stable` branch was meant to hold release-quality code. It moved only
when a release was copied onto it, and its last hotfix was zingo-mobile#1707.
No build reads it.

zingolib retired its own `stable` in zingolib/0064 and cuts each release
from a tested candidate, with a short-lived release line for fixes. The app
takes its Binding Layer by Published Commit of zingolib (zingo-mobile/0020),
and a release line here keeps the pin of the candidate it fixes.

## Decision

`dev` is the one long-lived branch, and every release is cut from it.

A release starts as a candidate: a commit that carries the next prod
version and build and the next beta build, tagged and shipped as a beta.
The prod tag goes on the commit of a candidate that testers passed, and
nothing is committed between them. While a candidate is under test, the
beta channel carries candidates alone.

When a candidate needs a fix, a release line `release/zingo-X.Y.Z` branches
from its tag, takes the fixes and nothing else from `dev`, and merges back
into `dev` after each candidate. A hotfix after a release is a patch cycle
on a line branched from the prod tag. A fix that needs zingolib takes a
zingolib candidate published from zingolib's own release line, and a line
never pins the head of zingolib `dev`.

The candidate becomes the release at the mobile lead's discretion, on the
named reports a tracking issue per cycle collects.

The procedure, the tag and branch names, the cadence and the bar `dev` has
to hold are specified in `docs/sop/SOP001-release.md` of zingo-mobile,
which this record governs and does not repeat.

`stable` is retired.

## Considered options

Keeping `stable` as a hotfix base was rejected for the cost zingolib/0064
found: a second branch whose only content is the back-port that feeds it.
A release line from the prod tag gives the same isolation and is deleted
when the release ships.

Cutting prod from the head of `dev` after a beta was tested was rejected.
The head holds whatever merged during the test window, and that code
reaches users untested.

A separate release commit for the prod version after the candidate was
rejected. Bumping both channels in the candidate keeps the tested commit
and the shipped commit identical.

## Consequences

`dev` carries the stability promise. A pull request merges only when the
work it describes is complete, and an arc that cannot land in complete
increments uses an integration branch.

The About screen descriptor, the release workflow, CI branch filters and
the repository rulesets need changes the specification lists before the
first release under it.

Testers lose betas from the head of `dev` while a candidate is under test.
A two-week cadence keeps that window and every release line short.
