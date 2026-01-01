Formål

At holde fuldt overblik over udvikling uden tunge processer.

Én sandhed: GitHub Issues + Projects + Milestones.

Grundprincipper (ikke til diskussion)

Alt arbejde starter med en Issue

Bug, feature, enhancement eller tech debt

Én issue = ét problem

Ingen kode uden issue

Alle issues skal have:

Label(s)

Milestone

Issues flyttes på Project boardet
→ status gættes ikke i hovedet

Issue-typer

Brug altid de definerede skabeloner.

Bug

Bruges når noget:

crasher

loader forkert

viser forkert data

bryder forventet adfærd

Feature

Bruges når noget:

ikke findes endnu

udvider eksisterende funktionalitet

skaber ny bruger-værdi

Enhancement / Tech debt

Bruges når noget:

virker, men er dårligt / langsomt / grimt

skal refaktoreres, ryddes op eller forenkles

Labels – sådan bruges de
Type (altid præcis én)

bug

feature

enhancement

tech-debt

Prioritet (altid præcis én)

priority: high – blokerer brugere / release

priority: medium – vigtig men kan vente

priority: low – nice-to-have

Platform (hvis relevant)

ios

android

web

backend

Milestones (det vigtigste)
Hvad er en milestone?

En forpligtelse – ikke en ønskeliste.

Typer

Sprint-baseret

Sprint 1

Sprint 2

Sprint 3

Release-baseret

v1.0

v1.1

Regler

Alle aktive issues skal have én milestone

Backlog-issues ligger i:

Backlog milestone

Når et sprint starter:

Issues flyttes fra Backlog → Sprint X

Et sprint er lukket, når milestonen er lukket

Sprints – sådan kører vi dem
Sprint-længde

1–2 uger (vælg én og hold fast)

Sprint start

Vælg sprint (Sprint X)

Flyt issues fra Backlog

Prioritér hårdt
→ hellere 5 færdige end 15 halve

Sprint undervejs

Issues flyttes på boardet:

Backlog

In Progress

In Review

Done

Blokeret arbejde mærkes med:

blocked

Sprint slut

Sprint afsluttes ved at:

lukke milestonen

Ikke-færdige issues:

flyttes til næste sprint
eller

flyttes tilbage til Backlog

Ingen “næsten færdige”.

Project Board – Kanban-regler
Kolonner

Backlog – ikke startet

In Progress – der arbejdes aktivt

In Review – klar til test / review

Done – færdig og lukket

Regler

En person må maks have:

1–2 issues i In Progress

“Done” betyder:

issue er lukket

Hvornår er en issue færdig?

En issue må kun lukkes når:

Acceptance criteria er opfyldt

Ingen kendte sideeffekter

Eventuelle bugs er enten:

løst

eller oprettet som nye issues

Luk altid med en kort kommentar, fx:

Løst ved X. Testet på iOS og Android.

Commit-regel (kort)

Hvis relevant:

Brug issue-reference i commits:

Fixes #42

Closes #17

Automatisk lukning er tilladt – og anbefalet.

Det vi ikke gør

Ingen arbejde uden issue

Ingen “mentale TODOs”

Ingen mega-issues med 10 problemer

Ingen uendelige sprints

Minimumssetup (opsummering)

For at systemet virker, bruger vi kun:

GitHub Issues

Labels

Milestones

Ét Project board

Alt andet er støj.

Mulige næste skridt

Færdig Sprint 0 / Sprint 1-plan baseret på aktuelle bugs

Bug → sprint-prioritering baseret på impact

Klar regel for “hvornår er noget release-klart”