---
title: Pénz és élet
theme: zinc emerald
colors: amber violet sky
---

![data:elet:1h](https://ourworldindata.org/grapher/life-expectancy.csv?csvType=filtered&country=HUN~AUT~POL~ROU~NOR~JPN~KOR~IND~USA~BRA~MEX~NGA~ETH~ZAF)
![data:gdp:1h](https://ourworldindata.org/grapher/gdp-per-capita-worldbank.csv?csvType=filtered&tab=line&time=1990..latest&country=HUN~AUT~POL~ROU~NOR~JPN~KOR~IND~USA~BRA~MEX~NGA~ETH~ZAF)
![data:orszagok](orszagok.csv)

@center-center

# Tovább élnek a gazdagabb országokban?

Három forrás, egy grafikon.

---

# Aki gazdagabb, _többnyire_ tovább él

~~~chart
data: elet + gdp + orszagok
on: Code = iso, Year
x: gdp.GDP per capita as Egy főre jutó GDP
y: elet.Life expectancy as Élettartam
color: Kontinens
type: scatter
where: Year = 2020
~~~

@note
Minden pont egy ország 2020-ban. A GDP dollárban, az árszínvonalhoz igazítva.

---

# Ugyanez számokkal

~~~table
data: elet + gdp + orszagok
on: Code = iso, Year
columns: Ország, elet.Life expectancy as Élettartam, gdp.GDP per capita as Egy főre jutó GDP
where: Year = 2020 and (Kontinens = "Európa" or Kontinens = "Ázsia")
sort: -elet.Life expectancy
~~~

---

# Magyarország és Ausztria

~~~chart
data: elet + orszagok
on: Code = iso
x: Year
y: Life expectancy
color: Ország
where: Year >= 1950 and (Code = "HUN" or Code = "AUT")
~~~

---

# Források

- Élettartam: [Our World in Data](https://ourworldindata.org/grapher/life-expectancy)
- GDP: [Our World in Data, Világbank](https://ourworldindata.org/grapher/gdp-per-capita-worldbank)
- Országok és kontinensek: saját lista, `orszagok.csv`
