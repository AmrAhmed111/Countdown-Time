# Countdown timer

A countdown to the end of the current year, shown with flip-card digits.

**Demo:** https://amrahmed111.github.io/Countdown-Time/

## Features

- Counts days, hours, minutes and seconds down to 31 December, 23:59:59 of the current year
- Flip animation on each digit (Flipdown.js)
- Shows "Timer is ended" when it reaches zero
- Font Awesome icons, custom web fonts

## Stack

HTML, CSS and JavaScript. Flipdown.js for the flip animation. No build step.

## Run locally

```bash
git clone https://github.com/AmrAhmed111/Countdown-Time.git
cd Countdown-Time
python3 -m http.server 8000
```

Open `http://localhost:8000`. The target date is set in `vendor/js/main.js`.

## What it demonstrates

Wiring a third party component to a page, and keeping a live timer in sync with the clock.
