# Map Timeline Video Maker

Turn your travel history into a video. Import your Google Maps Timeline or a GPS track, and the page draws every trip on a 3D globe, stops at the places you visited, and gives you a vertical MP4 ready for Reels, Shorts and TikTok.

![Map Timeline Video Maker](preview.png)

## Open the app

### 👉 [map-timeline-generator.vercel.app](https://map-timeline-generator.vercel.app/)

It is free, needs no account and no install. It runs in your browser.

## What you get

- An opening descent from space to where your trips are
- Every trip drawn as a line, in date order
- A stop at each main place, with its name, date and an optional photo
- A running distance counter and a progress bar across the dates
- A closing card with total kilometres, trips, days out, places, and distance by way of travel
- A 1080 × 1920 MP4 at 30 or 60 frames per second

## How to use it

1. Open [the app](https://map-timeline-generator.vercel.app/) in Chrome or Edge on a computer. It opens with made-up sample trips so you can see how it works.
2. Under **Your trips**, choose your own file. It replaces the sample.
3. Check the **Main places**. They are picked for you; rename, remove or add as you like.
4. Pick a **Year**, a **Style**, and a **Video length** if you want a specific one.
5. Press **Preview** to watch it.
6. Press **Export MP4**. The video downloads when rendering finishes.

Export draws the video frame by frame, so it takes longer than the video itself. You can leave the tab in the background while it works.

## Getting your trips

| Where your trips are | File to import |
| --- | --- |
| Google Maps Timeline on Android | `Timeline.json` |
| Google Maps Timeline on iPhone | `location-history.json` |
| Older Google Takeout exports | the monthly `Semantic Location History` files, or `Records.json` |
| A GPS app or sports watch | `.gpx` |
| Google Earth or My Maps | `.kml` (not `.kmz`) |
| Other tools | GeoJSON |

**Exporting Google Maps Timeline on Android:** open Settings → Location → Location services → Timeline → Export Timeline data. Move the file to your computer and import it.

**Exporting on iPhone:** open Google Maps → your profile picture → Your timeline → the three dots → Location and privacy settings → Export Timeline data.

No file yet? Download [`sample-timeline.json`](sample-timeline.json) from this page and import it to try things out.

## Main places

The app works out your destinations on its own:

- It groups the spots where you stayed or where trips ended.
- It treats the place you spent the most time at as home.
- It picks up to 12 places farthest from home and looks up their names.

You stay in control:

- **Rename** a place by typing over its name.
- **Remove** a place with its Remove button.
- **Add** another spot found in your trips from the list, or type any place name.
- **Find main places automatically** picks them again from your trips.
- **Add photo** shows your picture when the video reaches that place.

## Year and dates

Your file can hold many years. The **Year** dropdown lists every year in it. Pick one, pick All, or set your own From and To dates. The year shown in the video, the distance and the places all follow your choice.

## Styles

| Style | Look |
| --- | --- |
| Satellite glow | Satellite imagery over 3D terrain with warm glowing lines |
| Neon night | Dark map with cyan lines and a pink glow |
| Red route | Light map with a red dashed trail |
| Vintage map | Sepia map with a dotted brown trail |
| Neon lines on black | No map: a flat view with neon lines in changing colours and every place name on screen |
| Earth with labels | Flat satellite view with place names, an amber route and a big distance counter |
| Black and white | Greyscale satellite with white lines and a yellow highlight |

## Timing

- **Video length** – the total length in seconds. Leave it empty and the app decides.
- **Hold at each place** – how long the camera rests on each stop.
- **Travel between places** – how long the routes take to draw.
- **Frame rate** – 30 or 60 fps.

If the length you ask for is too short for the number of places, the app tells you the shortest it can do.

## Your privacy

- Your files are read inside your browser. They are not uploaded and nothing is stored on a server.
- The one thing sent out is the position of each main place, to OpenStreetMap, to look up its name. Untick **Look up place names** before importing to send nothing.
- **Save trips file** keeps your trips and renamed places on your own computer so you can load them again later.

## Questions

**Which browser should I use?**
Chrome or Edge on a computer gives the best result. Other browsers fall back to recording the preview in real time.

**Why does the export take so long?**
Each frame waits for the map to load fully, so the video is sharp. A one-minute video is 1,800 frames.

**The place names are wrong or too general.**
Type over any name to fix it.

**It picked places I don't care about.**
Remove them, then use Add to bring in the ones you want.

**Does it work on a phone?**
The page opens, but exporting video needs a computer.

## Credits

Maps and imagery © Esri and its data providers · Terrain © Mapterhorn · Place names © OpenStreetMap contributors

Made with AI. The source code is not public.
