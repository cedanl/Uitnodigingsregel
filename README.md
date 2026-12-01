# <img src="references/logo-uitnodigingsregel.png" alt="Logo van de Uitnodigingsregel" height="40" align="right"> Uitnodigingsregel

> Onderdeel van de projectpagina [De Uitnodigingsregel](https://github.com/cedanl/uitnodigingsregel-overzicht).

Deze app maakt een ranglijst van studenten op volgorde van hun risico op uitval in het eerste jaar. De modellen leren van eerdere cohorten van je eigen instelling en de app draait op je eigen computer.

De methode, het proces van data tot gesprek, de toolkit en de ondersteuning staan op de [projectpagina](https://github.com/cedanl/uitnodigingsregel-overzicht). Deze README en de [documentatie](https://cedanl.github.io/Uitnodigingsregel/) gaan over het installeren en gebruiken van de app.

## Demo
De video laat in tweeënhalve minuut zien hoe de app werkt: de analyse starten, de ranglijst lezen, de modelkwaliteit beoordelen en de resultaten downloaden. De opname is gemaakt met de synthetische demo-data.

https://github.com/user-attachments/assets/84753be8-9766-4323-a829-636e53b1a781


# Aan de slag

Volledige documentatie: **[cedanl.github.io/Uitnodigingsregel](https://cedanl.github.io/Uitnodigingsregel/)**

## Datavoorbereiding

Je kunt de app uitproberen met de meegeleverde synthetische demo-data. Voor eigen data heb je een bestand met trainingsdata en een bestand met predictiedata nodig. De eisen aan die bestanden staan in [Je data aanleveren](https://cedanl.github.io/Uitnodigingsregel/data-aanleveren/).

SQL-voorbeeldcode voor de invoerdata staat in de [Uitnodigingsregel_datapreparatie](https://github.com/cedanl/Uitnodigingsregel_datapreparatie) repo. Een overzicht van de basisvariabelen staat in de [data dictionary](docs/Variabelen_Definities_v4.xlsx).

## Installatie

### Via Scoop (Windows, aanbevolen)
Installeer [Scoop](https://scoop.sh) als je dat nog niet hebt, en voer daarna uit:
```powershell
scoop bucket add uitnodigingsregel https://github.com/cedanl/Uitnodigingsregel
scoop install uitnodigingsregel
uitnodigingsregel
```

### Handmatig (Windows, macOS, Linux)
1. Installeer [uv](https://docs.astral.sh/uv/getting-started/installation/):

   **Windows (PowerShell):**
   ```powershell
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```
   **macOS / Linux:**
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

2. Clone de repository:
   ```
   git clone https://github.com/cedanl/Uitnodigingsregel.git
   cd Uitnodigingsregel
   ```

3. Installeer dependencies:
   ```
   uv sync
   ```

Quarto, waarmee de app het rapport over modelkwaliteit maakt, wordt in deze stap mee geïnstalleerd.

## Gebruik

### App
Start de app. Na een installatie via Scoop is het commando `uitnodigingsregel --open`.
```
uv run uitnodigingsregel --open
```
Kies de demo-data of upload je eigen bestanden en start de analyse. De app toont per model een ranglijst van studenten en maakt op verzoek een rapport over datakwaliteit en modelprestaties. Hoe je die leest, staat in [Resultaten lezen](https://cedanl.github.io/Uitnodigingsregel/resultaten-lezen/).

### Zonder app
Zet je bestanden neer als `data/01-raw/user_data/train.csv` en `data/01-raw/user_data/pred.csv`. Ontbreken ze, dan wordt de demo-data gebruikt.

Draai de pipeline. De ranglijsten komen in `models/predictions/`.
```
uv run python main.py
```

Maak het rapport. Het HTML-bestand komt in de map van de repository.
```
uv run quarto render Model_analysis.qmd
```


## Contributors
Thank you to all the people who have already contributed to Uitnodigingsregel [[contributors](https://github.com/cedanl/Uitnodigingsregel/graphs/contributors)].

<a href="https://github.com/tin900"><img src="https://github.com/tin900.png" width="50" height="50" alt="tin900"></a>
<a href="https://github.com/MondriaanBI"><img src="https://github.com/MondriaanBI.png" width="50" height="50" alt="MondriaanBI"></a>
<a href="https://github.com/asewnandan"><img src="https://github.com/asewnandan.png" width="50" height="50" alt="asewnandan"></a>
<a href="https://github.com/StevenRamondt"><img src="https://github.com/StevenRamondt.png" width="50" height="50" alt="StevenRamondt"></a>


## Credits
This product was originally created with [Cookiecutter Data Science](https://github.com/drivendataorg/cookiecutter-data-science) and migrated to the [CEDA package standard](https://github.com/cedanl/.github/tree/main/standards).

--------
