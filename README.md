# Life countdown calendar

A 3D life calendar built with [three.js](https://threejs.org/). Every cube is one day of a lifetime: grey for days already lived, pale for the days left, and a glowing orange cube for today. A live countdown of the days and weeks left stands on a distant wall behind the grid.

## Features

- **One cube per day:** each year is laid out as weeks × weekdays, with the years arranged in a grid.
- **Adjustable life range:** set your birth date and life expectancy (20–120 years), or type the number of days left directly. You can show only the next N years, hide the days already lived, and change how many years go in each row.
- **Live countdown:** days left, weeks left, and a timer that ticks every second, shown on the page and on a far-away wall in the 3D scene.
- **Camera:** a Move / Rotate switch for left-drag (right-drag does the other one), scroll to zoom, **Today** to fly in to today's block, **Reset view**, and **Full screen**.
- **Diary:** click today or any past day to write an entry in a small card next to the block. Days with entries turn teal. A folding side list shows all your entries, with search.
- **Settings:** date language (Auto / English / 中文), and an on/off switch for the 3D timer wall.
- **Export:** a PNG of the current view, the three.js scene as JSON, and your calendar data (including diary entries) as JSON.

## Run it

It's a single `index.html` file with no build step. Open it in a browser, or visit the GitHub Pages site for this repository.

three.js is loaded from the jsDelivr CDN, so you need an internet connection the first time you open it.

## Your data

Your settings and diary entries are saved only in your own browser (`localStorage`). Nothing is sent to a server. To keep a backup or move your diary to another browser, use **Export → Calendar data (JSON)**.
