---
title: A víz
theme: slate sky
colors: amber violet emerald
---

```svg csepp
<svg viewBox="0 0 200 240">
  <defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#7dd3fc"/><stop offset="1" stop-color="#0284c7"/></linearGradient></defs>
  <path d="M100 8C100 8 24 104 24 156a76 76 0 0 0 152 0C176 104 100 8 100 8Z" fill="url(#g)"/>
  <path d="M58 160a42 42 0 0 0 34 40" fill="none" stroke="#fff" stroke-width="12" stroke-linecap="round" opacity=".7"/>
</svg>
```

```svg molekula
<svg viewBox="0 0 520 380" font-family="system-ui, sans-serif" text-anchor="middle" font-weight="700">
  <path d="M260 140L120 270M260 140L400 270" stroke="#94a3b8" stroke-width="20" stroke-linecap="round"/>
  <circle cx="260" cy="140" r="92" fill="#ef4444"/>
  <circle cx="120" cy="270" r="58" fill="#e2e8f0"/>
  <circle cx="400" cy="270" r="58" fill="#e2e8f0"/>
  <g font-size="64"><text x="260" y="163" fill="#fff">O</text><text x="120" y="292" fill="#0f172a">H</text><text x="400" y="292" fill="#0f172a">H</text></g>
  <g font-size="44"><text x="260" y="38" fill="#fca5a5">δ−</text><text x="120" y="372" fill="#7dd3fc">δ+</text><text x="400" y="372" fill="#7dd3fc">δ+</text></g>
</svg>
```

```csv vizkeszlet
hol,szazalek
Sós víz,97.5
Édesvíz,2.5
```

```csv edesviz
hol,szazalek
Jég és hó,68.7
Felszín alatti víz,30.1
Tavak és folyók,1.2
```

```csv fajho
anyag,kJ
Víz,4.18
Olívaolaj,2.0
Homok,0.8
Vas,0.45
```

```csv osztaly
nev,pohar
A,5
B,6
C,4
D,6
E,7
F,6
G,3
H,70
```

![data:duna:1h](https://flood-api.open-meteo.com/v1/flood?latitude=47.5&longitude=19.00&daily=river_discharge&past_days=60&forecast_days=14#daily)
![data:eso:1h](https://api.open-meteo.com/v1/forecast?latitude=47.5&longitude=19.04&daily=precipitation_sum&timezone=auto&past_days=14&forecast_days=7#daily)
![data:ivoviz](https://ourworldindata.org/grapher/proportion-using-safely-managed-drinking-water.csv?csvType=filtered&country=HUN~IND~ETH~OWID_WRL&tab=line)
![data:etel](https://ourworldindata.org/grapher/water-withdrawals-per-kg-poore.csv)

@center-center

![wallpaper](https://thumb.wikimedia.org/wikipedia/commons/thumb/7/76/Breaking_waves%2C_S%C3%A8te_cf03.jpg/1920px-Breaking_waves%2C_S%C3%A8te_cf03.jpg)

![Vízcsepp|45%](#csepp)

# A _víz_

Egy egyszerű molekula, ami nélkül nem lennénk itt.

@note
Kérdés kezdésnek: ki ivott ma már vizet? Mennyit?

A csepp nem külön kép: az SVG kódja ebben a dokumentumban van.

---

# A kék bolygó

- A felszín nagyjából _hetven százaléka_ víz
- A testünk több mint fele is az
- Mégis kevés belőle az __iható__

***

![](https://thumb.wikimedia.org/wikipedia/commons/thumb/9/97/The_Earth_seen_from_Apollo_17.jpg/1920px-The_Earth_seen_from_Apollo_17.jpg)

@note
A képet az Apollo–17 legénysége készítette 1972-ben.

---

# A Föld vize

```chart
data: vizkeszlet
x: hol
y: szazalek
type: pie
```

***

# Ebből az édesvíz

```chart
data: edesviz
x: hol
y: szazalek
type: pie
```

@note
A tavak és folyók vize az édesvíznek is csak bő egy százaléka.

---

# Mi az a víz?

$$
\ce{2H2 + O2 -> 2H2O}
$$

- Két _hidrogén_, egy __oxigén__
- Fogd meg az egérrel, és forgasd!

***

[[https://pubchem.ncbi.nlm.nih.gov/compound/962]]

---

# Apró mágnesek

A molekula egyik vége kicsit negatív, a másik kicsit pozitív, ezért vonzzák egymást.

> [!tip] Ettől kerek a csepp
> Ezt hívjuk felületi feszültségnek.

![Vízmolekula](#molekula)

---

# Szilárd, folyékony, gáz

[[https://phet.colorado.edu/hu/simulations/states-of-matter-basics]]

@note
Előbb tippeljenek: mozognak a részecskék a jégben?

Utána melegítsük fel a jeget, és nézzük meg.

---

# Melegítünk

@reveal 1
**Olvadás:** a jégből víz lesz, 0 °C-on

@reveal 3
**Forrás:** a vízből gőz lesz, 100 °C-on

***

# Hűtünk

@reveal 2
**Fagyás:** a vízből jég lesz

@reveal 4
**Lecsapódás:** a gőzből víz lesz

@note
A két oldal felváltva jelenik meg, a számozott reveal miatt.

---

# Lassan melegszik

$$
Q = c \cdot m \cdot \Delta T
$$

A víz fajhője több mint **kilencszerese** a vasénak, ezért enyhébb az idő a tengernél.

***

```chart
data: fajho
x: anyag
y: kJ as kJ / (kg · °C)
```

---

> [!question] Miért úszik a jég a vízen?
> Beszéljétek meg a szomszédotokkal!

@reveal
> [!success] Mert ritkább
> Fagyáskor a molekulák szabályos rácsba állnak, és több helyet foglalnak. Ezért pattan szét a fagyasztóban felejtett üveg.

@reveal
> [!love] Szerencsénk van
> A tó felülről fagy be, alatta a halak túlélik a telet.

---

# A víz körforgása

```mermaid
graph LR
  A[Tenger] --> B[Párolgás] --> C[Felhő] --> D{Hideg van?}
  D -->|igen| E[Hó] --> F[Gleccser] --> G[Folyó]
  D -->|nem| H[Eső] --> G
  G --> A
```

![sound:0-20](https://upload.wikimedia.org/wikipedia/commons/transcoded/8/8a/Sound_of_rain.ogg/Sound_of_rain.ogg.mp3)

@note
Vetítéskor húsz másodpercig eső hallatszik.

Az ábrára kattintva kitölti a képernyőt.

---

# Ugyanaz a víz

Felhő, vízesés, tenger: a víz úton van.

***

![gallery:4sec](https://thumb.wikimedia.org/wikipedia/commons/thumb/6/64/Summer_clouds_over_Tuntorp_3.jpg/1920px-Summer_clouds_over_Tuntorp_3.jpg)
![gallery](https://thumb.wikimedia.org/wikipedia/commons/thumb/6/6e/Iceland_-_2017-02-22_-_Gullfoss_-_3684.jpg/1920px-Iceland_-_2017-02-22_-_Gullfoss_-_3684.jpg)
![gallery](https://thumb.wikimedia.org/wikipedia/commons/thumb/2/2a/Big_wave_breaking_in_Santa_Cruz.jpg/1920px-Big_wave_breaking_in_Santa_Cruz.jpg)

---

# Csap a sejt falán

Az _akvaporin_ nevű fehérje átengedi a vizet, szinte minden mást kint tart.

A vesénk is ezzel dolgozik.

***

[[https://www.rcsb.org/structure/1J4N]]

---

# A Duna most

Az időszakban a legtöbb **{{duna: max(river_discharge)}}**, a legkevesebb **{{duna: min(river_discharge)}}** köbméter víz folyt le másodpercenként.

```chart
data: duna
x: time
y: river_discharge as m³ másodpercenként
```

@note
Élő adat: modellből becsült vízhozam Budapest közelében. Két hónap múlt, az utolsó két hét előrejelzés.

---

# Esett az eső Budapesten?

```chart
data: eso
x: time
y: precipitation_sum as milliméter
type: bar
```

@note
Két hét múlt, egy hét előrejelzés. Élő adat.

---

# Kinek jut biztonságos ivóvíz?

```chart
data: ivoviz
x: Year
y: "Share of the population using safely managed drinking water"
color: Entity
```

@note
A lakosság százalékában.

---

# Ennyi víz kell egy kilóhoz

```chart
data: etel
x: Entity
y: "Freshwater withdrawals per kilogram" as liter
sort: -liter
top: 8
```

@note
Csak a felhasznált édesvíz, az esővíz nincs benne.

---

# Hány pohár vizet ittál?

| Mutató | Pohár |
|---|---:|
| Átlag | {{osztaly: avg(pohar)}} |
| **Medián** | **{{osztaly: median(pohar)}}** |
| Módusz | {{osztaly: mode(pohar)}} |

> [!bug] Valaki elírta
> A 7 helyett 70 került be. Az átlag elszállt, a medián nem.

***

```table
data: osztaly
columns: nev as Tanuló, pohar as Pohár
sort: -pohar
```

---

# Tiszta víz: hosszú út

```mermaid
timeline
  i. e. 312 : Róma első vízvezetéke
  1804 : Szűrt víz egy egész városnak, Paisley
  1854 : John Snow kútja, London
  1908 : Klórozott ivóvíz, Jersey City
```

@note
John Snow térképen mutatta meg, hogy a kolera egy kút körül terjed.

---

# A szökőkút íve

A vízsugár útja _parabola_:

$$
y = x \tan\alpha - \frac{g x^2}{2 v^2 \cos^2\alpha}
$$

***

[[https://www.desmos.com/calculator/zukjgk9iry]]

---

# Kulacs, nem palack

- Újratölthető
- Olcsóbb
- Nem lesz belőle szemét

***

![Kulacs](https://cdn.jsdelivr.net/gh/KhronosGroup/glTF-Sample-Assets@main/Models/WaterBottle/glTF-Binary/WaterBottle.glb)

---

# Honnan jött a víz?

[[https://youtu.be/RwtO04EXgUE]]

---

@layout AAA/BCD

@center-center

# Mit tehetsz te?

***

## _Otthon_

Zárd el a csapot fogmosás közben.

***

## __A boltban__

Kevesebb marhahús, kevesebb víz.

***

## ___Az iskolában___

Szólj, ha csöpög a csap.

---

@center-left

![bg](https://thumb.wikimedia.org/wikipedia/commons/thumb/6/6e/Iceland_-_2017-02-22_-_Gullfoss_-_3684.jpg/1920px-Iceland_-_2017-02-22_-_Gullfoss_-_3684.jpg)

# Köszönöm a figyelmet!

Olvass tovább a telefonodon.

***

@center-center

![qr](https://www.usgs.gov/water-science-school)

---

# Források

- **Adat:** [USGS](https://www.usgs.gov/water-science-school/science/how-much-water-there-earth), [Open-Meteo](https://open-meteo.com), [Our World in Data](https://ourworldindata.org/water-use-stress)
- **Kép:** Christian Ferrer (CC BY 4.0), Pierre-Selim Huard (CC BY 4.0), W.carter (CC BY-SA 4.0), Brocken Inaglory (CC BY-SA 3.0), NASA
- **Hang:** Effib (CC BY-SA 3.0)
- **3D és kísérlet:** Khronos Group, PubChem, RCSB PDB, PhET, Desmos
- **Videó:** TED-Ed, Zachary Metz
