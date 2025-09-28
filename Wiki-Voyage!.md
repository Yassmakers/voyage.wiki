# Scrum documentatie

**Project:** Voyage — PSEMO (25/26)
**Versie:** 1.0  
**Uitgave:** 22-09-2025
**Adres & contact:** Stadhuisstraat 18, 1315 HA Almere · T: 088 469 6600 · www.windesheim.nl  
**Auteurs:** Yassine Messaoudi (s1188088), Sedäle Hoogvliets (s1175387) 
**Coach:** Rob Kaesehagen

> Dit document beschrijft hoe we Scrum toepassen in het **Voyage**-project: een PWA voor groepsreizen waarin je samen een trip plant, activiteiten kiest en een gedeeld reisschema (itinerary) opbouwt.

---

## Inhoudsopgave
- [Inleiding](#inleiding)
- [Definition of Done (DoD)](#definition-of-done-dod)
- [MoSCoW](#moscow)
- [Acceptatiecriteria](#acceptatiecriteria)
- [Value Area](#value-area)
- [Story Points](#story-points)
- [Tijdsberekening](#tijdsberekening)
- [Business Value](#business-value)
- [Scrum Poker](#scrum-poker)
- [Gebruik van Github Project Boards](#Gebruik-van-github-Project-boards)
- [Sprintplanningen (Sprint 0 t/m 7)](#sprintplanningen-sprint-0-tm-7)
- [Sprint Reviews — samenvattingen](#sprint-reviews--samenvattingen)
- [Retrospectives](#retrospectives)
- [Backlog Export](#backlog-export)

---

## Inleiding
Dit document geeft een overzicht van sprintplanningen en -reviews voor **Voyage**. We beschrijven doelen, taken en bijzonderheden per sprint, inclusief op te leveren documentatie en behaalde resultaten. Daarnaast lichten we onze **Definition of Done**, **Acceptatiecriteria**, **MoSCoW-prioritering**, **Business Value**, **Story Points**, **Value Areas** en het gebruik van **Github Boards** toe.

De context van Voyage:
- Een **PWA** voor groepsreizen.  
- Kernfeatures: **trip aanmaken**, **itinerary genereren en bewerken (drag & drop)**, **interesseprofielen (Travel Styles)**, **polls (bijv. waar eten we?)**, **delen/exporteren**.

---

## Definition of Done (DoD)
### Wat is de Definition of Done (DoD)?
Een set heldere criteria die bepaalt wanneer een product backlog item (PBI) echt **klaar** is.

### Onze Definition of Done
1. Code volgt afgesproken richtlijnen/standaarden (linting, naming, structuur).  
2. Functionele test(en) uitgevoerd en groen (unit/integration of e2e waar passend).  
3. Code review door minimaal één teamlid (PR goedgekeurd).  
4. Succesvolle build & deploy naar de **productie-omgeving** (Vercel).  
5. Zowel **technische** als **gebruikersdocumentatie** bijgewerkt.  
6. Product Owner heeft expliciet **acceptatie** gegeven.

> _Toelichting voor Voyage:_ We releasen klein en vaak; elke release moet een zichtbare verbetering voor trip-planning of samenwerking bevatten.

---

## MoSCoW
### Wat is MoSCoW?
Een methode om prioriteit aan eisen te geven: **Must**, **Should**, **Could**, **Won’t**.

### Hoe passen wij MoSCoW toe?
We koppelen per item een prioriteit + numerieke waarde, waarbij **Must** de hoogste prioriteit vertegenwoordigt. Voor Voyage gelden o.a.:
- **Must:** Trip aanmaken, basis-itinerary, activiteiten toevoegen/verwijderen, basis-auth.  
- **Should:** Travel Styles, drag & drop, poll voor dinerkeuze.  
- **Could:** Offline cache light, theming.  
- **Won’t (nu):** Geavanceerde offline sync, complexe analytics.

---

## Acceptatiecriteria
### Wat zijn Acceptatiecriteria?
Meetbare criteria die bepalen of een **user story** wordt geaccepteerd.

**Soorten:**  
- **Functioneel:** Wat moet de gebruiker kunnen?  
- **Niet-functioneel:** Prestaties, betrouwbaarheid, toegankelijkheid, beveiliging.

### Hoe passen wij Acceptatiecriteria toe?
Per user story formuleren we concrete, testbare checks (Given/When/Then waar nuttig).  
Voorbeelden Voyage (functioneel):
- *Trip aanmaken:* binnen **≤30s** kunnen invullen en opslaan.  
- *Itinerary genereren:* eerste voorstel binnen **≤2 min** na “Nieuwe trip”, passend bij bestemming, data en geselecteerde interesses.  
- *Bewerken:* activiteiten **drag & drop**, toevoegen, verwijderen zonder page refresh.

Niet-functioneel (voorbeelden):
- *Beveiliging:* alleen uitgenodigden kunnen bewerken; invite-tokens server-side gevalideerd.  
- *Toegankelijkheid:* belangrijke acties keyboard-toegankelijk en focus states aanwezig.

---

## Value Area
**Value Areas** helpen focussen tussen technische en zakelijke waarde.

- **Architectural Value:** framework- en data-keuzes, performance-optimalisaties, CI/CD, auth, rol- en rechtenmodel.  
- **Business Value:** features voor gebruikers en stakeholders: sneller plannen, polls voor keuzes (bijv. eten), duidelijk itinerary-overzicht en delen/export.

We labelen elk backlog-item met een primaire Value Area om balans te bewaken.

---

## Story Points
### Wat zijn Story Points?
Abstracte maat voor **inspanning**, **complexiteit** en **risico**.

### Hoe passen wij Story Points toe?
We scoren de drie dimensies en bepalen 1–10 punten. Boven **8** splitsen we op.

**Voorbeeld-scorekaart**  
| Dimensie | Score |
|---|---|
| Hoeveelheid werk | 3 |
| Complexiteit | 4 |
| Risico | 4 |
| **Totaal (SP)** | **4** |

---

## Tijdsberekening
> Richtlijn: 1 punt ≈ **1–2 uur**.

| Punten | Indicatie inspanning |
|---:|---|
| 1 | 1–2 uur |
| 2 | 3–4 uur |
| 3 | 5–6 uur |
| 4 | 7–8 uur |
| 5 | 9–10 uur |
| 6 | 11–12 uur |
| 7 | 13–14 uur |
| 8 | 15–16 uur (kandidaat voor opsplitsen/Epic) |

---

## Business Value
### Wat is Business Value?
Impact op doelen zoals **gebruikersgemak**, **adoptie**, **retentie**, **omzet** (in brede zin), **kostenreductie**.

**Voorbeelden in Voyage-context:**
- Meer trips aangemaakt per week (adoptie).  
- Sneller beslissen via polls (efficiëntie/tevredenheid).  
- Delen/export van itinerary (virale groei / terugkerend gebruik).  
- Betere onboarding (drop-off omlaag).

### Wat kun je met Business Value doen?
We combineren **Business Value** met **Story Points** voor relatieve ROI.  
Items met hoge waarde en lagere SP gaan eerder de sprint in.

### Hoe passen wij Business Value toe?
We geven elk item een categorie:
- **Grote waarde**  
- **Goede waarde**  
- **Redelijke waarde**  
- **Weinig waarde**  
- **Geen waarde**

---

## Scrum Poker
Techniek om Story Points te schatten. Ieder kiest onafhankelijk (bijv. 1, 2, 3, 5, 8), kaarten tegelijk omdraaien, discussiëren tot consensus.

> In Voyage gebruiken we online planning poker en leggen we argumentatie kort vast in het item.

---

## Gebruik van Github Project Boards
We hanteren de volgende statussen:
1. **No Status/Ideas/Placeholder** — ruwe concepten.  
2. **Backlog To‑Do** — gepland, klaar om op te pakken.  
3. **Committed** — in uitvoering.  
4. **Impediment** — geblokkeerd.  
5. **Testing** — in (e2e) testfase.  
6. **Done** — afgerond (voldoet aan DoD).

Bij elk item tonen we: titel, beschrijving, MoSCoW, SP, Business Value, Value Area, acceptatiecriteria en links naar PR’s/builds.

---

## Sprintplanningen (Sprint 0 t/m 7)

### Sprint 0 · 2 sep – 14 sep
**Algemeen:** School & Teams · Aanwezig: alle teamleden  
**Doelen / US:**
- **PVA**: aanleiding, planning & organisatie, competenties, scope & risico’s.  
- Probleemanalyse, verwachte resultaten, werkafspraken.
**Bijzonderheden:** verkennende sprint; basis gelegd.  
**Documentatie:** Projectdefinitie & Product vision board.


---

## Sprint Reviews — samenvattingen
**Sprint 0 (2–14 sep)**  
- PD opgesteld, scope & risico’s gedefinieerd, eerste planning.


---

## Retrospectives
**Retrospective Sprint 0 — Summary**
- **Keep:** sprintdoelen (3 votes), sprintreviews met demo’s (2).  
- **Add:** meer samen doen (4).  
- **Less:** minder discussies (1), sprint afraffelen (3).  
- **More:** meer automatiseren van deployments (3).  
- **Work items:** —  

---

