# Welcome to the Porchfest Walkabout App

## Summary
Porchfest Walkabout is a mobile app for Ithaca's [Porchfest](https://www.porchfest.org/) music festival. While you walk around Ithaca during the festival window, it uses your location and the performance schedule to tell you which band is play ing on the porch nearest to you. This app allows festival-goers the freedom to wander where the music takes them and easily find out what performers they're enjoying.

Read more about Porchfest [here](https://en.wikipedia.org/wiki/Porchfest), and sign up to be a volunteer at Ithaca Porchfest [here](https://www.porchfest.org/volunteer/)!

## Project status

This project is in development. The final version will hopefully be deployed by Summer 2027. For more info on versions, look [here](#versions-and-roadmap).

- Current features: 
   - location permission and tracking while in app
   - nearest-band detection
   - 'coming soon' screen
   - 'band' screen showing band name
   - 'get closer to a porch' screen
   - 'after-festival' screen showing overview of visited bands
   - demo mode
- In progress:
   - location tracker that updates every few feet
   - details on band screen
- Future features:
   - "bookmark" favorite bands
   - post-festival automatic Spotify playlist creation
   - multi-town selection

## Versions and roadmap

| Version | What's new | Status |
| --- | --- | --- |
| v1 |Designed for Ithaca Porchfest, the app uses location tracking to display name of closest ban during the festival window, with simple before- and after-festival screens. | Complete |
| v2 | During the festival window, this Ithaca app displays porch address, band name, and set duration when close to a porch, as well as a simple chronological overview of bands visited on the after-festival screen. The post-festival overview also shows duration spent listening to each band.  | In Progress |
| v4 | The opening screen contains a dropdown option, allowing users to choose from all towns that participate in Porchfest. (This requires implementation of a data collection/data management system, which is yet to be chosen.) | ToDo | 

## Background and credits

I started this app as my senior year project at Ithaca College (Fall 2026) under the mentorship of Professor Doug Turnbull. I designed the layout, chose tools and frameworks, engineered the interactions, and wrote the front-end and data pipeline. The development of this app was part mobile development exploration, part local-music passion project, and part agentic programming experimentation. Because this app uses TypeScript, a language I didn't know at the beginning of this project, the initial content of the files was provided by LLMs. LLMs in combination with my own online research aided in brainstorming and selecting the right framework and architecture for this app. Comments in the code show where LLMs contributions remain unchanged.

## Requirements

- Node.js 22.13 or newer (includes npm): https://nodejs.org
- Git
- Ways to view the app:
   - web browser (easiest)
   - Android phone with Expo Go (see Quick start)
   - Android emulator from Android Studio
- Python3 (for refreshing the festival data)

## Quick start

1. Clone the repo and install packages:

```bash
git clone https://github.com/codemasterfrankie/porchfest-walkabout-app.git
cd porchfest-walkabout-app
npm install
```

2. Start the dev server:

```bash
npx expo start
```

You should see a QR code and a list of keyboard shortcuts. To open the app:
- in a browser: press `w` (most reliable)
- on Android phone: install the correct version of Expo Go, then scan QR code
- in Android emulator: press `a` (requires Android Studio)

## Demo mode

Because Porchfest happens one day a year (in Ithaca 2026: September 20, 12 - 6pm), the app has a demo mode that uses made up times and locations.

In src/app/index.tsx:
- `DEMO_MODE = true` uses `DEMO_TIME` and `DEMO_COORDS` instead of your device's real time and location.
- Try different scenarios by commenting in different `DEMO_TIME` or `DEMO_COORD` options.
- Set `DEMO_MODE = false` to use your real time and location.
- Outside of the festival window, you'll see the "see you next year" screen

## How the app works

1. The app initially asks for location permission and monitors your device's location.
2. It checks the current time against the festival time window. Before the festival window, a "coming soon" screen will be displayed. After the festival window, a "see you next year" screen will show.
3. During the festival window, the app looks through it's data to find every performer that is playing right now (each performance is assumed to last 60 minutes) and measures your distance to each porch.
- If the closest porch is within 50 meters, it shows that band's name and details on the screen.
- If the closest porch is not within 50 meters, it tells you to get closer to a porch.
- The constants for festival times, set length, and max distance to a porch are at the top of src/app/index.tsx and are changed manually when needed.

## Project structure

```bash
src/
    app/ # screens and navigation
        _layout.tsx # app shell shared by every screen
        index.tsx # home screen: location, time, and nearest-band logic
    components/ # screens shown my index.tsx (BandScreen, ComingSoonScreen, FindPorchScreen, SeeYouNextYearScreen)
        ...
    data/
        porches.ts # GENERATED festival schedule, don't edit by hand
    scripts/ # Python pipeline that builds porches.ts
        ...
    utils/
        distance.ts # calculates distance in meters between two sets of coordinates
assets/ # icons, splash images
app.json # Expo config: app names, icons, permissions
```

## Refreshing festival data

The schedule found in `src/data/porches.ts` is built for the Ithaca Porchfest website in three steps. When the schedule changes (i.e. is updated a few weeks before the festival), you can update the app's data via the following:

1. Set up python (just do once):
```bash
cd src/scripts
python3 -m venv venv
source venv/bin/activate # windows: venv\Scripts\activate
pip install -r requirements.txt
```
2. In order, run the scripts from inside `src/scripts`:
```bash
python scrape.py # from Ithaca Porchfest website, creates performers.json
python geocode.py # from performers.json, adds coordinates and creates performers_geo.json
python make_porches.py # writes ../data/porches.ts
```
- `geocode.py` uses OpenStreetMap's free Nominatim service, which allows one request per second. The first run will be slow. Results are cached in `geocode_cache.json`, so later runs will be faster.
- For a new year/date/time, update the URL in `scrape.py` and `FESTIVAL_DAY`, `FESTIVAL_START`, and `FESTIVAL_END` in `src/app/index.tsx`.
- `scrapeJ.py` is experimental and is not part of the python pipeline.
- note: `scrape.py` and `geocode.py` write into whatever folder the programmer is currently in, so `cd src/scripts` first. `make_porches.py` can be run from anywhere.

## How to Contribute

1. Fork the repo!
2. Pull the latest `master`, then create a branch for one change: `git checkout -b feature/short-description`
3. Make small commits with clear messages ("add set time to BandScreen").
4. Before pushing, make sure the app still starts, and run `npm run lint`.
5. Push your branch and open a pull request into master, including details of what changed and how you tested it.
6. Someone else reviews and merges. Don't push directly to master. Feel free to put ideas and bugs into GitHub Issues, and check the issues list for open work!

## Troubleshooting
- The Expo Go app says the project is incompatible: see the Expo Go documentation [here](https://docs.expo.dev/troubleshooting/expo-go-version-mismatch/)
- App always shows the "see you next year page": demo mode is off and the festival is over (see [Demo mode](#demo-mode))
- Location never loads in the browser: allow location access in the browser's site settings
- Something weird happens after switching branches: run `npm install` again, then `npx expo start -c` (clears the cache)

## License

MIT License

Copyright (c) 2026 Jaden Rieck

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
