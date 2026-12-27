---
title: Élő adatok
theme: zinc orange
colors: amber violet emerald
---

![data:rengesek:5min](https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/4.5_week.csv)
![data:idojaras:15min](https://api.open-meteo.com/v1/forecast?latitude=47.5&longitude=19.04&daily=temperature_2m_max,temperature_2m_min&timezone=auto#daily)
![data:arfolyam:1h](https://api.frankfurter.dev/v1/2026-01-01..?base=EUR&symbols=HUF#rates)
![data:latogatok:1min](https://docs.google.com/spreadsheets/d/1V5zkmtjZ9p9mZIP1yXKrnAs7wBQ6-CUKZvwEsw0jAHw/edit#gid=1629687412)
![data:energia:1min](https://docs.google.com/spreadsheets/d/1V5zkmtjZ9p9mZIP1yXKrnAs7wBQ6-CUKZvwEsw0jAHw/edit#gid=101)
![data:kave:1min](https://docs.google.com/spreadsheets/d/1V5zkmtjZ9p9mZIP1yXKrnAs7wBQ6-CUKZvwEsw0jAHw/edit#gid=102)
![data:eladas:1min](https://docs.google.com/spreadsheets/d/1V5zkmtjZ9p9mZIP1yXKrnAs7wBQ6-CUKZvwEsw0jAHw/edit#gid=103)
![data:elettartam](https://ourworldindata.org/grapher/life-expectancy.csv?csvType=filtered&country=HUN~AUT~JPN)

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

---

[[https://youtu.be/RwtO04EXgUE]]

@note
Videó a telefonos vezérlés kipróbálásához.
