Formål

At holde fuldt overblik over udvikling uden tunge processer.
Én sandhed: GitHub Issues + Projects + Milestones.

1. Grundprincipper (ikke til diskussion)

Alt arbejde starter med en Issue

Bug, feature, forbedring, tech debt

Én issue = ét problem

Ingen kode uden issue

Alle issues har:

Label(s)

Milestone

Issues flyttes på boardet – ikke gættet i hovedet

2. Issue-typer

Brug skabelonerne.

Bug

Når noget:

crasher

loader forkert

viser forkert data

bryder forventet adfærd

Feature

Når noget:

ikke findes endnu

udvider eksisterende funktionalitet

giver ny bruger-værdi

Enhancement / Tech debt

Når noget:

virker, men er dårligt / langsomt / grimt

skal refaktoreres eller forenkles

3. Labels (hvordan de bruges)
Type (altid én)

bug

feature

enhancement

tech-debt

Prioritet (altid én)

priority: high – blokerer brugere / release

priority: medium – vigtig men kan vente

priority: low – nice-to-have

Platform (hvis relevant)

ios, android, web, backend

4. Milestones (det vigtigste)
Hvad er en milestone?

En forpligtelse, ikke en ønskeliste.

Typer

Sprint-baseret

Sprint 1, Sprint 2, Sprint 3

Release-baseret

v1.0, v1.1

Regler

Alle aktive issues skal have én milestone

Backlog-issues ligger i:

Backlog milestone

Når et sprint starter:

Issues flyttes fra Backlog → Sprint X

Et sprint er lukket, når milestone er lukket

5. Sprints – sådan kører vi dem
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

Blokeret arbejde mærkes med blocked

Sprint slut

Sprint afsluttes ved at:

lukke milestone

Ikke-færdige issues:

flyttes til næste sprint

eller tilbage til Backlog

Ingen “næsten færdige”.

6. Project Board (kanban-regler)
Kolonner

Backlog – ikke startet

In Progress – der arbejdes aktivt

In Review – klar til test/review

Done – færdig + lukket

Regler

En person må maks have:

1–2 issues i In Progress

“Done” = issue er lukket

7. Hvornår er en issue færdig?

En issue må kun lukkes når:

Acceptance criteria er opfyldt

Ingen kendte sideeffekter

Eventuelle bugs er enten:

løst

eller oprettet som nye issues

Luk med en kort kommentar:

Løst ved X. Testet på iOS og Android.

8. Commit-regel (kort)

Hvis relevant:

Brug issue-reference:

Fixes #42

Closes #17

Automatisk lukning er tilladt – og anbefalet.

9. Det vi ikke gør

Ingen arbejde uden issue

Ingen “mentale TODOs”

Ingen mega-issues med 10 problemer

Ingen uendelige sprints

10. Minimumssetup (opsummering)

For at systemet virker, skal vi kun bruge:

GitHub Issues

Labels

Milestones

Ét Project board

Alt andet er støj.

Hvis du vil, kan næste step være:

en færdig Sprint 0 / Sprint 1 plan ud fra jeres nuværende bugs

en bug → sprint prioritering baseret på impact

en ”hvornår er noget release-klart”-regel