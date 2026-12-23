# 🌱 Habitly

A simple habit tracker that runs in the browser: add habits, check them off every day, and watch your streaks and weekly progress grow.

![Habitly screenshot](screenshot.png)

## Live demo

👉 https://atishaysingh0577.github.io/HabitlyAtishay/

## Features

- Add habits with a name and an emoji (Enter key works too), with checks for empty and duplicate names
- Mark a habit complete for today, click again to undo
- Delete a habit with a confirmation
- Streak counter on every card (a streak does not reset in the morning before you complete today's habit)
- Live summary: done today, best streak, and weekly completion rate
- Weekly bar chart of the last 7 days, with today highlighted
- Filters: All, Done today, Pending (the selected filter stays after every action)
- Dark mode: follows your system setting on the first visit, then remembers your choice
- Smooth animations: fading cards, growing chart bars, a pop on Complete and a bump on streaks (turned off for visitors who prefer reduced motion)
- Daily motivational quote from an API, with an offline fallback
- Your data is saved in your browser with localStorage
- Responsive: works on phones (360px), tablets and laptops
- Accessible: labelled icon buttons, visible focus outlines and good contrast in both themes

## Tech used

- HTML5 (semantic tags)
- CSS3 (variables, Grid, Flexbox, media queries, keyframe animations)
- JavaScript (ES6+, no frameworks or libraries)
- localStorage and the Fetch API
- GitHub Pages for hosting

## Run it locally

Download or clone this repo and open `index.html` in your browser. There is nothing to install.

## Built during

CodGen Frontend Development Internship (4 weeks).
