# Radio streamer

A 3D AM/FM radio that finds real stations near you and plays their live internet streams. It is one HTML file with no build step.

**Live page:** https://chbecerr.github.io/radio-streamer/ (once GitHub Pages is on)

## Turn on GitHub Pages

1. Open **Settings > Pages** in this repository.
2. Under **Build and deployment**, set Source to **Deploy from a branch**.
3. Choose the `main` branch and the `/ (root)` folder, then **Save**.

The page is usually up within a few minutes. Pages serves it over https, which phones require before a page can ask for location.

## Using it

- Tap **Use my location**, or type a city or ZIP code.
- Turn the dial to tune. There is static between stations.
- Tap the antenna to search farther, and the switch on top to change band.
- The Web band holds stations whose directory name has no AM or FM frequency.

## How it works

- Stations come from [Radio Browser](https://www.radio-browser.info/), a community directory. Coverage depends on what volunteers have listed.
- City and ZIP lookup uses [Open-Meteo](https://open-meteo.com/)'s geocoding service.
- The 3D model uses [three.js](https://threejs.org/). Streams in HLS format use [hls.js](https://github.com/video-dev/hls.js) where the browser needs it. Both load from jsDelivr.
- Your position is rounded to one decimal place (about 7 miles) before it is sent to Radio Browser. Your last place, range and volume are saved only in your browser.

## Limits

- Streams use mobile data and run several seconds behind the broadcast.
- iPhones don't let web pages set the volume, so the knob can only mute there.
- Only https streams can play, and some listed stations may be offline.

## Run it locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.
