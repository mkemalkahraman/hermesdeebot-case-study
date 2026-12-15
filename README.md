# Hermes DeeBot: a robot vacuum run from chat (case study)

A robot vacuum that I run from a chat and from my own web panel, not from the phone app. It cleans rooms in the order I give, draws its route live and says so when something went wrong.

![Hermes DeeBot screens: a live route, rooms in cleaning order, a closed-door warning and the map history](img/banner.png)

**Read the full case study: https://mkemalkahraman.github.io/hermesdeebot-case-study/**

## At a glance

- A command line tool that an AI assistant calls from a chat, and a web panel that works on a phone
- Python 3.14 and aiohttp; the panel is plain HTML, CSS and JavaScript
- 579 automated tests (560 Python, 19 JavaScript), run with a fake robot and a fake clock
- 25 Python modules, every one type-checked
- About three weeks from the first version to 0.3.1

## What it does

- **Chat and panel:** one sentence or a few taps start the same kind of job; rooms are cleaned in the order given
- **Live route:** while the robot cleans and someone watches, the route is redrawn every 20 seconds
- **Map record:** a copy of the map after each cleaning and every six hours, with a warning if rooms appear or disappear
- **Closed door:** a robot that comes home without entering a room is reported, with the name of the room
- **Honest status:** a missing or odd reading becomes "unknown"; the rest of the screen keeps working
- **Careful updates:** the panel is updated only while the robot is on its dock, and goes back to the previous version if a step fails

## Lessons from real bugs

- **The same rooms, cleaned twice:** throwaway scripts misread that the robot was already working. One tested command and a one-job lock replaced them.
- **The finished job that cleaned nothing:** a closed door gave no error, so the job counted as done. "No error" is not the same as "done".
- **138,000 questions a day:** the panel asked the robot for news every five seconds, day and night. The pace now depends on need.
- **The feature I took out:** automatic search for a lost robot failed four reviews. Now a person starts it with a button.
- **The update that would have said "fine":** after a failed restart the old version could still answer the check.
- **It worked here and nowhere else:** two new folders broke the installation on a clean machine, and the automatic check caught it.

The full write-up is on the [case study page](https://mkemalkahraman.github.io/hermesdeebot-case-study/#lessons).

## About this repository

- **No source code is published here.** This is a case study only.
- **All screenshots use invented data.** The floor plan, rooms, routes and dates are made up for this page.
- The app's interface is in Turkish. The labels are explained next to each screen.
- This is a personal project. Not affiliated with or endorsed by Ecovacs.

## Credit

Built with Claude as a pair programmer. Product decisions, house rules and testing with the real robot are mine.
