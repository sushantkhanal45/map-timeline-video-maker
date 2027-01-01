# Map Timeline Video Maker

Turn your travel history into a video. Import your Google Maps Timeline or a GPS track, and the page draws every trip on a 3D globe, stops at the places you visited, adds music, and gives you a vertical MP4 ready for Reels, Shorts, TikTok and stories.

![Map Timeline Video Maker](preview.png)

## Open the app

### 👉 [map-timeline-generator.vercel.app](https://map-timeline-generator.vercel.app/)

It is free, needs no account and no install. It runs in your browser.

## What you get

- A bold title and year, on screen from the very first frame so it works as the video's cover
- An opening descent from space to where your trips are
- Every trip drawn as a line, in date order
- A moving point that shows how you travelled: a car, bus, train, plane, bicycle, motorbike or walking icon
- Flights drawn as one curved line, with a plane that points the way it is flying and stays in the picture
- A camera that eases out of each stop and into the next, with no sudden jumps
- A stop at each main place, with its name, date and an optional photo
- A running distance counter and a progress bar across the dates
- A music track: your own song, or free music you search for in the app
- A closing card where your total kilometres count up, followed by trips, days out, places, your biggest day and longest trip, and a bar for each way of travel
- An ending line, "More to explore", that arrives like a film title before the video fades to black
- A 1080 × 1920 MP4, or a quicker 720 × 1280 one, at 24, 30 or 60 frames per second

## How to use it

1. Open [the app](https://map-timeline-generator.vercel.app/) in Chrome or Edge, on a computer or a phone. It opens with made-up sample trips so you can see how it works.
2. Under **Your trips**, drop your file into the box, or click or tap the box to choose it. It replaces the sample.
3. Check the **Main places**. They are picked for you; rename, remove or add as you like.
4. Pick a **Year**, a **Style**, a song under **Music**, and a **Video length**.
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

## How your routes are drawn

The video shows what your file recorded. The one thing it fills in is a long flight.

- Google Maps Timeline saves a point every few minutes, not a continuous track. Where two points in a row are more than 2 km apart, the line stops and picks up again at the next point. Nothing is drawn across the gap, so you will not see straight lines cutting across the map.
- A single jump of more than 300 km is taken as a flight, as when you move to another country. This works within a trip, and between the end of one trip and the start of the next when nothing was recorded in between. Flights your file already names keep their single line too.
- The distance counter uses the distance Google recorded for each trip, so the total stays right even where part of the line is missing. A flight the app adds between two trips counts as its straight-line distance.

## Main places

The app works out your destinations on its own:

- It groups the spots where you stayed or where trips ended.
- It treats the place you spent the most time at as home.
- It picks up to 12 places farthest from home and looks up their names.

You stay in control:

- **Rename** a place by typing over its name.
- **Remove** a place with its − button.
- **Add** another spot found in your trips with the + button, or type any place name.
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

**Route colours** lets you keep the colours of the style, give every trip its own colour, or colour the routes by way of travel.

## Music

- **Your own song** – drop an audio file into the music box.
- **Free music** – type a word such as "calm" or "travel", press **Search**, and press **Use** on a result. The results come from [Openverse](https://openverse.org/) and only include songs whose licence allows use in a video.
- **Start the song at** picks where in the song the video begins. **Volume** sets how loud it is.
- The song fades in, fades out with the closing card, and starts again if it is shorter than the video.
- If a song asks for credit, it is named on the closing card, and **Copy credit** copies the line for your caption.

Free-music search allows only a few searches a day from one connection. A song from your computer always works.

## Titles and the ending

- **Title** and **Year** are set in heavy type with an accent bar. They are fully visible on the first frame, so that frame works as the cover when you post the video, and they stay at the top afterwards. The year fills itself in from the dates you picked.
- **Closing line** is the last thing in the video. It starts as "More to explore"; type your own to change it, or clear it to leave it out.
- The closing line arrives like a film title: the letters rise out of a blur one by one, a thin line draws out underneath, and the video ends on a short fade to black.

## Timing

- **Video length** – 20, 30, 45 or 60 seconds. 60 seconds fits an Instagram or Facebook story. **As long as it needs** lets the app decide.
- **Hold at each place** – how long the camera rests on each stop.
- **Travel between places** – how long the routes take to draw.
- **Video size** – **1080p**, or **720p fast**. The smaller size exports much sooner; the satellite picture is slightly softer.
- **Frame rate** – 24, 30 or 60 fps. Fewer frames export sooner.

If the length you pick is too short for the number of places, the app tells you the shortest it can do.

## On a phone

The app rearranges itself for a phone screen:

- **Preview on top.** The video stays in view while you change settings. The round button on it makes it bigger or smaller.
- **Tap to play.** Tap the preview to play it, tap again to stop.
- **Shortcuts.** A row under the preview jumps straight to Your trips, Dates, Main places, Titles, Style, Music or Timing.
- **Buttons at the bottom.** Preview, Stop and Export MP4 are always within reach.
- **Sideways.** Turn the phone and the settings sit on the left with the preview on the right.

**Exporting on a phone.** A phone starts on **720p fast** and **24 fps** (both under Timing), which make the export several times quicker than 1080p at 30 fps. Switch the size and frame rate back if you want the sharpest video and can wait. Exporting has still only been tested on a computer, so if it fails on your phone, export on a computer instead.

**Use Wi-Fi if you can.** The app downloads the map pictures for the next 12 seconds of video while it works on the current frame, so a good connection makes the export quicker. Stopping early can waste a little data on pictures it had already fetched.

## Good to know

- **A refresh does not lose your work.** Your trips, places, photos, song and settings stay while the tab is open. Closing the tab erases them.
- **Light or dark.** The button at the top of the panel switches the theme, and the app remembers your choice.
- **Save trips file** keeps your trips and renamed places on your own computer so you can load them again another day.

## Your privacy

- Your files are read inside your browser. They are not uploaded, and nothing is stored on a server.
- The position of each main place is sent to OpenStreetMap to look up its name. Untick **Look up place names** before importing to send nothing.
- Map pictures and terrain are downloaded from Esri and Mapterhorn (or Google, if you add your own key), so those services can see which areas your video shows.
- If you search for music, the words you type go to Openverse, and the song you pick is downloaded from where it is hosted (Jamendo or Wikimedia Commons).

## Questions

**Which browser should I use?**
Chrome or Edge on a computer gives the best result. Other browsers fall back to recording the preview in real time.

**Why does the export take so long?**
Each frame is made only once its map pictures have loaded, so the video is sharp. A one-minute video is 1,440 frames at 24 fps and 1,800 at 30. To finish sooner, pick **720p fast**, **24 fps** or a shorter **Video length**, and use a fast connection.

**The place names are wrong or too general.**
Type over any name to fix it.

**Why are there gaps in my route?**
Your file has no points there. See [How your routes are drawn](#how-your-routes-are-drawn).

**It picked places I don't care about.**
Remove them, then use + to bring in the ones you want.

**Can I post a video with the free music?**
The search only shows songs that allow it. Where a song asks for credit, paste the copied credit line into your caption.

**Does it work on a phone?**
Yes, see [On a phone](#on-a-phone). It starts on a smaller, faster video size there; exporting has only been tested on a computer.

## Credits

Maps and imagery © Esri and its data providers · Terrain © Mapterhorn · Place names © OpenStreetMap contributors · Music search by Openverse

Made with AI. The source code is not public.
