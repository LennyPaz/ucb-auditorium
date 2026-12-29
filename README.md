# An auditorium in 3D

A 3D model of an auditorium, for the people who plan its new screens. Sit in any seat and see how two video walls or one projector look from there.

[![The view from a seat in row 3. Two video walls show the same slide, and the heads of the people in front cover part of them.](docs/row3.jpg)](https://lennypaz.github.io/ucb-auditorium/)

**[Try it in your browser](https://lennypaz.github.io/ucb-auditorium/)**

I built it in fall 2026 at Florida State University, where new screens were being planned for an auditorium. First it showed the two video walls. When the cost came up, I was asked for a version with a projector.

## What you can do

- Sit down. Row 3 seat, Back row, Front row and Presenter put you at eye level, and a click on any seated person takes you to their seat.
- Switch between 2 video walls and 1 projector while you’re seated, to compare size and view from the same seat. Brightness isn’t simulated.
- See the whole room with Overview and Top down. Drag to turn it, and scroll or pinch to zoom.
- Press Show panel to change the height of the screens, the place of the speakers and the console, and the size of the room.

Each setup has its own link: [two video walls](https://lennypaz.github.io/ucb-auditorium/#video-walls) and [one projector](https://lennypaz.github.io/ucb-auditorium/#projector).

## How it’s built

- One file, `index.html`, in plain JavaScript with Three.js r147. There’s no build step.
- The room, the seats and the people are drawn from numbers in the code. No 3D files are loaded, so a slider in the panel changes the room right away.
- Your settings are saved in your browser. Reset to defaults brings mine back.
- The seats come from the room’s floor plan. The heights are estimates from a site visit.

## How to run it

```bash
git clone https://github.com/LennyPaz/ucb-auditorium.git
```

Open `index.html` in a browser. There’s nothing to install. You need an internet connection, because Three.js and the font load from the web.

What the model showed about screen height: [What can you see from row 3? on LennyPaz.com](https://LennyPaz.com/work/auditorium/)
