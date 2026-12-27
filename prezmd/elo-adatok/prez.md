---
title: Élő adatok
theme: zinc orange
colors: amber violet emerald
---

![data:rengesek:5min](https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/4.5_week.csv)
![data:idojaras:15min](https://api.open-meteo.com/v1/forecast?latitude=47.5&longitude=19.04&daily=temperature_2m_max,temperature_2m_min&timezone=auto#daily)
![data:arfolyam:1h](https://api.frankfurter.dev/v1/2026-01-01..?base=EUR&symbols=HUF#rates)
![data:elettartam](https://ourworldindata.org/grapher/life-expectancy.csv?csvType=filtered&country=HUN~AUT~JPN)

~~~csv latogatok
nap,ora,fo
Hétfő,9,18
Hétfő,11,42
Hétfő,13,30
Hétfő,15,51
Hétfő,17,24
Kedd,9,22
Kedd,11,47
Kedd,13,28
Kedd,15,55
Kedd,17,31
Szerda,9,20
Szerda,11,39
Szerda,13,33
Szerda,15,58
Szerda,17,27
Csütörtök,9,16
Csütörtök,11,44
Csütörtök,13,29
Csütörtök,15,49
Csütörtök,17,35
Péntek,9,25
Péntek,11,36
Péntek,13,17
Péntek,15,12
Péntek,17,6
~~~

~~~csv energia
ev,forras,twh
2018,Atom,16
2018,Gáz,8
2018,Nap,1
2020,Atom,16
2020,Gáz,9
2020,Nap,3
2022,Atom,16
2022,Gáz,9
2022,Nap,5
2024,Atom,16
2024,Gáz,7
2024,Nap,9
~~~

~~~csv kave
szempont,fajta,pont
Savasság,Etióp,9
Savasság,Brazil,4
Testesség,Etióp,5
Testesség,Brazil,8
Édesség,Etióp,7
Édesség,Brazil,7
Keserűség,Etióp,3
Keserűség,Brazil,6
Illat,Etióp,9
Illat,Brazil,6
~~~

~~~csv eladas
honap,bolt,bevetel,koltseg
2026-01,Pécs,120,80
2026-01,Győr,95,70
2026-02,Pécs,140,85
2026-02,Győr,90,72
2026-03,Pécs,165,90
2026-03,Győr,130,78
~~~

@center-center

# Ezek az adatok _élnek_

Egy euró legutóbb {{arfolyam: last(HUF)}} forint volt.
---

![marks:image crop:3.4-6.4-96.6-93.6](images/image.webp)

```marks image
line pink text:70% line:70% 36.1,10.3 ..[feje]..> 42.8,38 Lúcsia
mark violet text:50% 77.3,28.8 19.2x19.2 ez egy szövegdoboz, amibe szöveget lehet rakni, akár sokat is, és akkor ahhoz igazodik
line 41.6,67.5 -> 49.8,54.6 a orra
@reveal
dot:sw violet text:80% line:135% 65.7,20.9 Jayson füle
@reveal
dot:se line:180% 37.1,43.9 lúcsia füle
@reveal
callout 44.8,73.1 28x16 -> 63.7,67 Stukker
```


---

# A hét legnagyobb földrengései

~~~table
data: rengesek
columns: place as Hely, mag as Erősség, time as Mikor
sort: -mag
top: 5
~~~

@note
A lista 5 percenként frissül.

---

# Milyen idő lesz Budapesten?

~~~chart
data: idojaras
x: time
y: temperature_2m_max as Nappal, temperature_2m_min as Éjjel
~~~

---

# Az euró idén

A legolcsóbb {{arfolyam: min(HUF)}}, a legdrágább {{arfolyam: max(HUF)}} forint volt.

~~~chart
data: arfolyam
x: key
y: HUF
~~~

---

# Meddig élünk?

~~~chart
data: elettartam
x: Year
y: Life expectancy
color: Entity
where: Year >= 1950
~~~

---

# Egy adat, két nézet

Összesen {{eladas: sum(bevetel)}} ezer forint.

~~~table
data: eladas
x: bolt as Bolt
y: sum(bevetel) as Bevétel, sum(koltseg) as Költség
~~~

***

~~~chart
data: eladas
x: honap
y: sum(bevetel) as Bevétel
color: bolt
type: bar
~~~

---

# Mikor jönnek a látogatók?

~~~chart
data: latogatok
x: ora
y: nap
value: fo as Látogató
type: heatmap
~~~

---

# Két kávé, öt szempont

- Az etióp savas és illatos
- A brazil testes
- Édesben egyformák

***

~~~chart
data: kave
x: szempont
y: pont
color: fajta
type: radar
~~~

---

# Miből lesz az áram?

~~~chart
data: energia
x: ev
y: twh as TWh
color: forras
type: area
~~~

***

~~~chart
data: energia
x: ev
y: twh as TWh
color: forras
type: stack
~~~

@note
Bal oldalt a változás, jobb oldalt évenként az összeg. Mintaadatok.

---

# Csak az utolsó két sor

~~~table
data: eladas
columns: honap as Hónap, bolt as Bolt, bevetel as Bevétel
rows: last 2
~~~

---

# Források

- Földrengések: [USGS](https://earthquake.usgs.gov)
- Időjárás: [Open-Meteo](https://open-meteo.com)
- Árfolyam: [Frankfurter](https://frankfurter.dev)
- Élettartam: [Our World in Data](https://ourworldindata.org/life-expectancy)
