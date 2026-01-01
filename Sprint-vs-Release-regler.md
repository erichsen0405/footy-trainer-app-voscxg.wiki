---
name: Sprint vs Release
about: Forskellen på sprints og releases – og hvordan de bruges sammen
---

## Sprint ≠ Release
Et sprint og en release er **to forskellige ting** med hvert sit formål.

---

## Sprint

### Definition
- Tidsboks (fx 1–2 uger)

### Formål
- At færdiggøre arbejde

### Output
- Færdige issues

### Resultat
- Potentielt releasable code  
  *(ikke nødvendigvis released)*

---

## Release

### Definition
- En bevidst beslutning

### Formål
- At levere færdige ændringer til brugerne

### Output
- Ny version  
  (fx `v1.1`, `v1.2`)

---

## Hvornår giver sprint → release mening?
Et sprint **kan** ende i en release når:

- I er i tidlig fase / kører hurtigt tempo
- Ændringerne er små
- App Store / web tillader hyppige releases
- Der er ingen tunge godkendelsesflows

➡️ I disse tilfælde **kan hvert sprint ende i en release**  
Men det er et valg – **ikke en regel**.

---

## Hvornår bør sprint ≠ release?
Sprint og release bør adskilles når:

- Større features går over flere sprints
- I vil samle flere ændringer i én levering
- I afventer feedback, test eller review
- App Store releases tager tid

➡️ Her kan **2–4 sprints føre til én release**.

---

## Praktisk tommelfingerregel (brug denne)

### Sprint-milestones = arbejde
- `Sprint 12`
- `Sprint 13`

### Release-milestones = levering
- `v1.3`

Et issue kan:
- ligge i `Sprint 12`
- senere blive en del af `v1.3`

---

## Anbefalet setup

- Brug **Sprint-milestones** til planlægning
- Brug **Release-milestones** kun når I faktisk shipper
- Luk sprint → flyt færdige issues
- Opret release **kun når I er klar**

---

## Kort sagt
**Sprint handler om tempo.**  
**Release handler om levering.**
