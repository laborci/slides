---
title: Meet PrezMD
theme: zinc orange
colors: amber violet emerald
---

@center-center

![22%](#logo)

# _You_ are the talk.

PrezMD: a presentation from a single text file

```svg logo
<svg xmlns="http://www.w3.org/2000/svg" viewBox="82 134 212 212"><path fill="#ff3a00" fill-rule="evenodd" d="M153,319C153,328.659 145.159,336.5 135.5,336.5C125.841,336.5 118,328.659 118,319L118,214C118,175.366 149.366,144 188,144C226.634,144 258,175.366 258,214C258,252.634 226.634,284 188,284C175.254,284 163.299,280.586 153,274.623L153,319ZM153,214C153,233.317 168.683,249 188,249C207.317,249 223,233.317 223,214C223,194.683 207.317,179 188,179C168.683,179 153,194.683 153,214Z"/></svg>
```

@note
This presentation is one Markdown file, too. Everything in it is made with the few marks I am about to show.

Go on with the right arrow or Space.

---

# Where does your preparation time go?

- Lining up text boxes
- Changing font sizes
- Pushing pictures around

***

@center-left

> [!quote] At midnight
> The slides look good. You have not rehearsed the talk once.

@note
Ask the audience: who has been there?

---

# What is PrezMD?

___

## _You_

Tell the story. They came for you.

***

## __The slide__

Shows what words cannot.

***

## ___PrezMD___

Does the layout: sizes, places, pictures.

---

# Why is it good?

- **You only write the content.** There are no sizes or positions to set.
- **Nothing to install.** It runs in the browser, from a link.
- **The file is yours.** It is plain text, and will still open in ten years.
- **The data is live.** Charts show the latest numbers.
- **Your phone is the remote.** With your notes and the next slide.

---

# Three steps

___

## 1. Write

A plain text file, in any editor.

***

## 2. Open

From your computer, a link or GitHub.

***

## 3. Present

In full screen, with your phone in hand.

@note
No account is needed for this. With a GitHub account you can also edit and save your decks right here.

---

@center-center

# So what can it do?

The code is on the left, the result is on the right.

---

# This is a slide

___

```md
# Our trip
- Three days
- Two cities
***
![](bridge.svg)
---
# The next slide
```

***

- `---` starts a new slide
- `***` starts a new panel on the same slide

That is enough for a whole presentation.

---

@center-center

# Two _words_

___

@center-center

`# Two _words_`

@note
There is no font size to set. Two words become huge. The next slide has a lot more text, so it is smaller.

---

# More text, smaller letters

- PrezMD tries the possible arrangements and picks the one with the largest text.
- Add one more sentence, and it arranges the whole slide again.
- On a tall screen the panels go below each other.
- All the panels of a slide share one text size, so they look like one piece.
- When there is too much on a slide, split it: one `---` does it.

---

# Header and footer

___

```md
# Header and footer
___
Left panel
***
Right panel
___
This is the footer
```

***

- Above the first `___` is the **header**
- Below the second one is the **footer**
- They are only as high as they need to be

___

This is the footer

---

# Your own layout

___

@layout -* AB AC

```md
@layout -* AB AC
```

- `-` only what it needs
- `*` shares the rest

***

> [!example] B
> Top right

***

> [!example] C
> Bottom right

@note
The signs in front are the columns: the first one is narrow, the second one takes the rest. Then come the rows: A runs down the left side, B and C are on the right. You rarely need this, as the automatic layout is usually good.

---

# Step by step, with notes

___

```md
You see this at once.

@reveal
This comes with the next key.

@reveal
And this one comes last.

@note
Only you can see this.
```

***

You see this at once.

@reveal
This comes with the next key.

@reveal
And this one comes last.

@note
Only you can see this: on your phone, or at the bottom of the window when it is not in full screen.

---

# Colors and boxes

___

````md
_first_, __second__, ___third___

> [!tip] Tip
> Some good advice.

> [!warning] Careful!
> Watch out for this.
````

***

_first_, __second__, ___third___

> [!tip] Tip
> Some good advice.

> [!warning] Careful!
> Watch out for this.

---

@bottom-left

![wallpaper](bridge.svg)

# A picture behind the slide

`![wallpaper](bridge.svg)`

@note
The picture gets darker by itself, so the text can be read. For the background of one panel write bg, for pictures taking turns write gallery.

---

# Draw on a picture

___

````md
![marks:bridge](bridge.svg)

```marks bridge
text: 130%
dot:s 25,31 Tower
line white 62,24 -> 51,63 Lowest point
```
````

***

![marks:bridge](bridge.svg)

```marks bridge
text: 130%
dot:s 25,31 Tower
line white 62,24 -> 51,63 Lowest point
```

@note
In the editor you can draw with the mouse, and it writes the code for you. The picture file itself does not change.

---

# Formulas

___

````md
$$
x_{1,2} = \frac{-b \pm \sqrt{b^2-4ac}}{2a}
$$

$\ce{2H2 + O2 -> 2H2O}$
````

***

$$
x_{1,2} = \frac{-b \pm \sqrt{b^2-4ac}}{2a}
$$

$\ce{2H2 + O2 -> 2H2O}$

---

# Diagrams

___

````md
```mermaid
graph LR
  A[Idea] --> B[Outline]
  B --> C{Clear?}
  C -->|yes| D[Talk]
  C -->|no| B
```
````

***

```mermaid
graph LR
  A[Idea] --> B[Outline]
  B --> C{Clear?}
  C -->|yes| D[Talk]
  C -->|no| B
```

---

# Videos, graphs, experiments

___

```md
[[https://www.desmos.com/calculator/zukjgk9iry]]
```

- YouTube
- Desmos, GeoGebra
- PhET simulations
- PubChem, RCSB molecules

***

[[https://www.desmos.com/calculator/zukjgk9iry]]

@note
The address is enough, between double square brackets. It is a live graph: you can drag it and zoom in.

---

# 3D models

___

```md
![](fish.glb)
```

Turn it with the mouse or a finger.

***

![Fish](https://cdn.jsdelivr.net/gh/KhronosGroup/glTF-Sample-Assets@main/Models/BarramundiFish/glTF-Binary/BarramundiFish.glb)

@note
The model is one of the glTF samples of the Khronos Group.

---

# A chart from data

___

````md
```csv coffee
month,cups
Jan,120
Feb,140
Mar,165
```

```chart
data: coffee
x: month
y: cups
type: bar
```
````

***

```csv coffee
month,cups
Jan,120
Feb,140
Mar,165
```

```chart
data: coffee
x: month
y: cups
type: bar
```

___

Made-up sample data

@note
The data can be in the deck, in a CSV or JSON file, behind a link, or in a shared Google Sheet.

---

# Live data from a link

___

````md
![data:rates:1h](https://api.frankfurter.dev/…)

```chart
data: rates
x: key as Date
y: HUF
type: line
```

One euro is {{rates: last(HUF)}} forints.
````

***

```chart
data: rates
x: key as Date
y: HUF
type: line
```

One euro is **{{rates: last(HUF)}}** forints.

___

Source: European Central Bank, frankfurter.dev. Refreshed every hour.

![data:rates:1h](https://api.frankfurter.dev/v1/2026-01-01..?base=EUR&symbols=HUF#rates)

@note
Nobody typed this number into the slide. It is the latest rate each time the deck is open, in the sentence, too.

---

# Filter, sort, add up

___

````md
```table
data: sales
columns: shop as Shop, sum(cups) as Cups
sort: -Cups
```

```table
data: sales
columns: month as Month, cups as Cups
where: shop = North
```
````

***

```table
data: sales
columns: shop as Shop, sum(cups) as Cups
sort: -Cups
```

```table
data: sales
columns: month as Month, cups as Cups
where: shop = North
```

___

Made-up sample data. Two sources can be joined, too: `data: one + two`

```csv sales
month,shop,cups
Jan,North,120
Jan,South,95
Feb,North,140
Feb,South,110
```

---

# Eight kinds of charts

___

```chart
data: power
x: year
y: twh
color: source
type: area
```

***

```chart
data: power
x: year
y: twh
color: source
type: stack
```

***

```chart
data: tastes
x: quality
y: points
color: coffee
type: radar
```

___

`type:` `line` `area` `bar` `stack` `pie` `scatter` `radar` `heatmap`. Made-up sample data

```csv power
year,source,twh
2018,Nuclear,16
2018,Gas,8
2018,Solar,1
2020,Nuclear,16
2020,Gas,9
2020,Solar,3
2022,Nuclear,16
2022,Gas,9
2022,Solar,5
2024,Nuclear,16
2024,Gas,7
2024,Solar,9
```

```csv tastes
quality,coffee,points
Acidity,Ethiopian,9
Body,Ethiopian,5
Sweetness,Ethiopian,7
Aroma,Ethiopian,9
Acidity,Brazilian,4
Body,Brazilian,8
Sweetness,Brazilian,7
Aroma,Brazilian,6
```

---

# Which value is good?

___

````md
```chart
data: room
x: hour
y: day
value: temp as Temperature
best: 20..24
type: heatmap
```
````

Green is ideal, blue is less, red is more.

***

```chart
data: room
x: hour
y: day
value: temp as Temperature (°C)
best: 20..24
type: heatmap
```

___

The temperature of a classroom, made-up sample data

---

# Your phone is the remote

___

1. Click the phone icon below
2. Scan the QR code
3. Turn the slides

***

- Your notes, a clock, the next slide
- Any slide with one tap
- Start and seek videos
- Point at charts

@note
Show it live! Go back to a chart, tap it on the phone, and the value you point at shows up on the projector.

---

# An editor in the browser

___

- See the result while you write
- Paste, crop and mark up pictures
- Find all your decks on GitHub in one library

***

@center-left

> [!info] Your files stay yours
> Saving puts everything in your own GitHub repository. PrezMD does not store your decks.

---

# That is all of it

___

| Mark | What it does |
|---|---|
| `---` | new slide |
| `***` | new panel |
| `___` | header, footer |
| `@note` | speaker notes |

***

| Mark | What it does |
|---|---|
| `@reveal` | step by step |
| `@layout AB AC` | your own layout |
| `@center-center` | where the content stands |
| `![…](…)` | picture, sound, data, QR code |

@note
The rest is ordinary Markdown. As it is all text, an AI can write the first draft, and you can spend the time on the talk.

---

@center-left

# _Your_ turn

Write a file, open it, and give your talk.

[prezmd.atomforge.eu](https://prezmd.atomforge.eu)

***

@center-center

![qr](https://prezmd.atomforge.eu)

`![qr](https://prezmd.atomforge.eu)`

@note
Thank you!

---

```csv room
day,hour,temp
Monday,8,18
Monday,9,19
Monday,10,20
Monday,11,23
Monday,12,23
Monday,13,24
Monday,14,27
Monday,15,25
Tuesday,8,19
Tuesday,9,20
Tuesday,10,22
Tuesday,11,23
Tuesday,12,24
Tuesday,13,26
Tuesday,14,27
Tuesday,15,26
Wednesday,8,17
Wednesday,9,19
Wednesday,10,19
Wednesday,11,21
Wednesday,12,23
Wednesday,13,23
Wednesday,14,25
Wednesday,15,25
Thursday,8,19
Thursday,9,19
Thursday,10,21
Thursday,11,23
Thursday,12,24
Thursday,13,25
Thursday,14,27
Thursday,15,26
Friday,8,20
Friday,9,21
Friday,10,23
Friday,11,24
Friday,12,25
Friday,13,27
Friday,14,28
Friday,15,27
```
