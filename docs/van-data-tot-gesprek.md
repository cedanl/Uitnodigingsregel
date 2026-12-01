# Van data tot gesprek

De app speelt een rol in vier stappen van het proces: data verzamelen, de analyse draaien, de modelkwaliteit beoordelen en de ranglijst delen. Het hele proces, van de voorbereiding binnen de instelling tot het gesprek met de student, staat op de [projectpagina](https://github.com/cedanl/uitnodigingsregel-overzicht#van-data-tot-gesprek).

```mermaid
flowchart LR
    A["Data verzamelen"] --> B["Analyse draaien"]
    B --> C["Kwaliteit beoordelen"]
    C --> D["Ranglijst delen"]
```

## Data verzamelen

Je hebt twee bestanden nodig: trainingsdata van eerdere cohorten en predictiedata van de huidige studenten. Beide komen uit je studentinformatiesysteem.

- Welke bestanden en kolommen nodig zijn: [Je data aanleveren](data-aanleveren.md).
- SQL-voorbeeldcode voor de export: [Uitnodigingsregel_datapreparatie](https://github.com/cedanl/Uitnodigingsregel_datapreparatie).
- Definities van de gebruikelijke variabelen: [data dictionary](Variabelen_Definities_v4.xlsx).

## Analyse draaien

Installeer de app, kies je bestanden, bevestig de uitgangspunten en start de analyse. De app traint drie modellen en maakt per model een ranglijst. Alles draait op je eigen computer.

Uitleg: [Aan de slag](aan-de-slag.md).

## Modelkwaliteit beoordelen

Maak in de app het rapport over modelkwaliteit voordat je een ranglijst gebruikt. Het rapport toetst de modellen op studenten die ze niet eerder hebben gezien en geeft een stoplicht: groen, geel of rood. Het stoplicht is een hulpmiddel bij de keuze welk model je gebruikt en hoe je de ranglijst inzet.

Uitleg: [Resultaten lezen](resultaten-lezen.md#het-rapport).

## Ranglijst delen

Download de ranglijst van het model dat het rapport aanbeveelt. Deel het bestand alleen met de begeleiders die de gesprekken voeren. Bepaal vooraf hoeveel studenten je uitnodigt; het rapport laat zien hoe de modellen presteren bij verschillende percentages.

Uitleg: [Resultaten lezen](resultaten-lezen.md#de-ranglijst).

## Volgend cohort

Aan het eind van het studiejaar weet je welke studenten zijn uitgevallen. Voeg dat cohort toe aan de trainingsdata en draai de analyse voor het volgende cohort opnieuw. Maak ook het rapport opnieuw: de modelkwaliteit kan per jaar verschillen.
