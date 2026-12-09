---
jupyter:
  jupytext:
    formats: ipynb,md
    text_representation:
      extension: .md
      format_name: markdown
      format_version: '1.3'
      jupytext_version: 1.19.5
  kernelspec:
    display_name: Python 3 (ipykernel)
    language: python
    name: python3
---

# Labjournaal brandblusproef

## Algemeen
In een jupyter labjournaal maak je gebruik van markdown. Voor veel gebruikte notaties, [check de documentatie](https://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/Working%20With%20Markdown%20Cells.html).

**Namen & studentnummer**

-  
- 


Het meten aan tehermodynamische cylci is lastig in een practicumsetting. In dit experiment doen we wel een poging om karakteristieken van zo'n cyclus te bekijken. We maken daarbij gebruik van een drukvat (brandblusser) waarbij we een druksensor en temperatuursensor tot onze beschikking hebben.

Deze proef bestaat uit drie delen: 
1. IJken van de te gebruiken druksensor
2. Bepalen van het doodvolume van een tube
3. Het vullen en leeglopen van een brandblusser

## Introductie
In de experimentele natuurkunde was het lang geleden gelukt om de krachten tussen ladingen te bestuderen zonder dat bekend was hoe groot die ladingen nu precies waren. Men laadde een metalen bol op en hield deze tegen een andere metalen bol van hetzelfde materiaal. Men redeneerde dat de ladingen op de bollen gelijk waren omdat ze van hetzelfde materiaal waren. Vervolgens plaatste men de bollen in een vacuüm en mat men de krachten tussen de bollen met een zeer gevoelige balans. Op deze manier kon men de krachten tussen de ladingen bestuderen zonder de absolute waarde van de ladingen te kennen. Dit trucje kon herhaald worden met andere bollen waarna een kwantitatieve beschrijving van de krachten tussen ladingen mogelijk werd.

Een soortgelijke meettechniek gaan we gebruiken om een druksensor te ijken. Van de sensor zijn wel wat dingen bekend, maar omdat de spanning van de Arduino niet overeenkomstig is met de gewenste spanning, zouden we deze moeten ijken. We weten dat de sensor lineair is, dus als we twee punten weten, kunnen we de rest van de curve bepalen. Nog beter zou het zijn om drie punten te nemen en zo ook het lineaire karakter van de sensor te bevestigen.

## Theorie
Een injectiespuit met een maximaal volume van 50 mL is gevuld met lucht. De spuit kan aan een kant afgesloten worden met een tube die verbonden is met een druksensor die de gasdruk meet. Door de zuiger van de spuit in te drukken, wordt het volume verkleind en de druk verhoogd. Wanneer we de druk langzaam in drukken verwachten we dat de druk in de spuit volgens de wet van Boyle toeneemt:

$$
    P_1 V_1 = P_2 V_2 
$$ (eq:Boyle)

Omdat de gemeten spanning van de druksensor lineair afhankelijk is van de druk, kan de druk uitgedrukt worden als:

$$
    P = a U + b
$$ (eq:lineair)


## Materialen
In dit experiment maken we gebruik van een druksensor en een temperatuursensor welke verbonden zijn met een Arduino. Een Arduino is een microcontroller: een stukje elektronica dat geprogrammeerd kan worden. Binnen het eerstejaars vak DEF leer je daar alles over. Voor nu is het belangrijk dat je begrijpt dat de Arduino de sensoren uitleest en de data wegschrijft naar een microSD. Deze kunnen we uitlezen met behulp van Python. Daarvoor hebben het programma `read_minisd_write_csv.py` geschreven. Deze maakt verbinding met de Arduino, vraagt naar de naam waaronder je de data op wilt slaan, leest de SD kaart uit en slaat deze op je computer op.

Run `pixi run python read_minisd_write_csv.py` om de data op je computer op te slaan - of: `pixi run read_data`.


```{tip}
De Arduino zou automatisch herkend moeten worden m.b.v. het script dat we hebben gemaakt. Gebeurt dit niet, vraag de TA. **NB:** de code is niet getest voor de MAC. 
```


### Werking Arduino
Wanneer de Arduino uitstaat, houd de **A**-knop drie seconden ingedrukt en deze zal opstarten. De Arduino is zo geprogrammeerd dat deze niets doet tenzij knop **B** of **C** ingedrukt wordt. Druk je knop **B** in, dan wordt de data op de SD kaart gewist. Druk je knop **C** in, dan start na 10 seconde de metingen.

Is je meting klaar, druk dan 3 seconde knop **C** in om de Arduino uit te zetten.

```{tip}
Het is handig om voordat je je eigen metingen gaat beginnen de SD kaart te wissen.
```


## Uitvoering Deel 1 & 2

### IJken van de druksensor
Stel de injectiespuit in op 40 mL en sluit de spuit aan op de druksensor door middel van een zo klein mogelijke tube. 

Start de Arduino op, en start de meetreeks door op knop **C** te drukken. Let op! De Arduino begint pas na 10 seconde te meten.

'Meet' de spanning van de druksensor bij atmosferische druk ($U_1$). Druk vervolgens de zuiger langzaam in tot 20 mL en 'meet' opnieuw de spanning van de druksensor, noteer deze waarde als $U_2$. Herhaal dit bij een volume van 10 mL. 

Stop de meting, lees de data uit en ga door met de volgende vragen.

```{exercise}
Beantwoord de volgende vragen.
```

1. Leg uit waarom een zo klein mogelijke tube gebruikt moet worden.
2. Welke waarde hoort bij de gasdruk bij 40 mL? Zoek deze waarde op.
3. Welke waarden horen bij de gasdruk bij 20 en 10 mL? 
4. Gebruik de drie punten om de waarden van $a$ en $b$ in {numref}`vergelijking {number} <eq:lineair>` te bepalen en controleer of de sensor inderdaad lineair is door de waarden te plotten.

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import curve_fit

#Jouw code
```

### Bepalen van 'dood' volume
Vervang daarbij de kleine tube voor een langere en bepaal het onbekende volume van de tube met een volgende meetserie waarbij je de druk en het volume bepaalt. Zorg ervoor dat ook drukken onder de 1 atm gemeten worden. 

```{tip}
Maak gebruik van een systematische fout in het volume om het volume van de tube te vinden.
```

```python

#Jouw code
```

## Vullen en leeglopen van een drukvat

## Introductie

Wanneer je een gas snel samenperst bij gelijkblijvende volume neemt de temperatuur toe. Wanneer je het gas vervolgens laat ontsnappen, neemt de temperatuur af omdat het gas arbeid verricht. 

We gaan eigenschappen van dit proces bestuderen. In dit practicum ga je een $p-t$-diagram van een brandblusser bestuderen en gebruiken om de specifieke warmte verhouding $\gamma$ te bepalen voor lucht.


```{warning}
De buis met de sensoren is kwetsbaar. Leg de brandblusser horizontaal op de tafel en steek de buis met sensoren met de usb kabel zijde er voorzichtig in.
```

## Experiment (60 min)
In dit experiment vullen we een brandblusser met lucht ($P_1, T_1=T_{atm}$). Dit proces is eigenlijk irrelevant voor deze proef, maar we kunnen uit de data halen dat de temperatuur stijgt wanneer de blusser gevuld wordt met lucht. Idealiter laten we het gas in de fles tot rust komen waardoor de temperatuur na het vullen iets kan dalen.

We laten de lucht snel ontsnappen totdat de druk gelijk is aan de atmosferische druk ($P_2=P_{atm}, T_2$). Dit gebeurt in zo'n korte tijd dat we aannemen dat dit een adiabatisch proces is. Doordat het gas arbeid verricht zal het gas afkoelen. Wanneer we dan, kort na het ontsnappen van de lucht, de kraan weer dicht doen, zal de druk in de fles weer toenemen doordat de temperatuur van het gas weer toeneemt ($P_3,T_3=T_{atm}$). 

In het eerste deel van het proces geldt: 

$$
  T_1^\gamma P_1^{1-\gamma} = T_2^\gamma P_2^{1-\gamma}
$$

met $\gamma$ de specifieke warmte verhouding: $\gamma=\frac{C_p}{C_V}$.

```{exercise}
Ga bovenstaande formule na.
```


Het tweede deel van het proces, het toenemen van de druk door verhogen van de temperatuur kan beschreven worden met de wet van Gay-Lussac:

$$ 
  \frac{P_2}{T_2} = \frac{P_3}{T_3}
$$


Onder de aanname dat $T_1 = T_3 = T_{atm}$ volgt hieruit:

$$
 \gamma=\frac{\ln{P_1}-\ln{P_{atm}}}{\ln{P_1}-\ln{P_3}}
$$

```{exercise}
1. Zet de druksensor voorzichtig in het brandblusapparaat. Vul de fles met lucht met behulp van de fietspomp (1 bar overdruk is voldoende). 
2. Wacht een tijdje. Waarom?
3. Knijp in de hendel zodat de lucht ontsnapt. Zodra het lucht niet meer ontsnapt, laat de hendel los zodat er geen uitwisseling van lucht meer is.
4. Wacht een korte tijd en haal dan je Arduino en de sd-kaart uit de blusser.
5. Lees de waarden uit in je eigen python script en bepaalde waarde van $\gamma$. Vergelijk deze met de literatuurwaarde ($\gamma = 1.45$)
6. Herhaal de gehele proef een aantal keer en bij verschillende drukken om ook de experimenteel verkregen waarden te vergelijken.
```

```{code-cell} ipython3
### Jouw code
```

```python

```
