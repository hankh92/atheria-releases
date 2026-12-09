Atheria Studio 2.0 · Windows and Android

# Atheria Studio user manual

How to play your music through Atheria Studio's sound engine: the library, the Playing page and its decks, the seven-stage sound chain, output to a DAC or a Wi-Fi player, the looks, and the Android app. Every picture is the app itself.

Edition of 5 December 2026, written from the app's current code. Pictures marked `Real` were captured on a listener's PC or phone; the others were drawn by the app's own screenshot tests from today's code, with sample albums.

<img src="img/tour-playing-dark.webp" alt="The Atheria Studio window in the Dark theme, Playing page with the Vinyl cover style" >

1. **Title bar**: Back, the pane toggle, the build number (What's new) and Search the library.
2. **Navigation pane**: the library's views, Playing, Sound Personalization, Headphone EQ, and Settings at its foot.
3. **The page**: here Playing, with the cover drawn as a turning record.
4. **Now playing card**: time, tap, the DAC's rate light and the delivery verdict.
5. **Front panel**: cover, transport, seek bar, Shuffle, Repeat, the output window and Queue.
6. **Meter bridge**: status line, CPU, buffer, ring, dropouts and late callbacks.

<a id="new"></a>
## New in this edition

The last manual was written on 30 November. Since then more than sixty changes have landed; these are the ones you will see.

- **Nine cover styles on Playing**: Vinyl, Sleeve and vinyl, CD, Full cover, Photo prints, Open reel, Cassette and Portable CD, beside the plain Cover. [Playing](#playing)
- **Tape hiss and vinyl surface**: Optional deck noise made by the engine, with a key on the deck and fine levels in Settings. [Deck noise](#noise)
- **Open reel VU meters**: The needles move with the music, and the album's cover is printed on both turning hubs.
- **Waveform seek bar**: A fine 960-slice waveform on a wide seek bar, for local and cloud tracks, with a time bubble over it.
- **Wide cover, Shuffle and Repeat beside the keys**: On the Playing page; the artist opens its page and "from album" opens the album.
- **Queue with covers on one line**: Every Queue row shows a cover; a mixed queue shows each track and its album on one line. [Queue](#queue)
- **Appearance**: Settings › Look is now Appearance: a Theme Accent per theme, a Materials surface, Classic or Hi-fi front panel and Interface size. [Appearance](#look)
- **Small screens**: The window fits down to 1150 × 640 and works on 1366 × 768 and 1280 × 720 screens.
- **Wi-Fi players get level meters**: The engine measures what it sends, so the true-peak meters work for a Wi-Fi player too.
- **Home and Edit Home**: A step-by-step guide to choosing, ordering and sharing Home's sections. [Home](#home)
- **Find album covers online**: A step-by-step guide to Find cover online, Choose cover and Find all. [Online covers](#covers)
- **Continue on other devices**: Home shows what your phone or another PC was playing, with Play here. [Continue](#continue)
- **On the phone**: Gapless, Audiophile Home, a Sleep timer in the side panel, Interface size, themed widgets, a name for your DAC, and a choice of favourite icon. [Android](#android)
- **Removed**: Convert to disk is gone from the Sound page; the command line's `convert` remains.

<a id="start"></a>
## Getting started

### Windows

Unzip the tester package anywhere and double-click `atheria-studio.exe`; nothing is installed. You need 64-bit Windows 10 or 11, a CPU with SSE4.2 and OpenGL graphics. DSD over DoP needs your DAC's ASIO driver.

The window opens at 1600 × 900, fitted to your screen. Open **Settings › Library & folders** and press **Add music folder…**; Atheria reads the tags and never changes your files.

A tester build stops at its expiry date. In its last three days it says so once a day.

### Android

The app runs on 64-bit ARM phones and players with Android 10 or later. Test builds are installed with adb; it is not on Google Play yet. A numbered test build stops after 7 days, with 7 more days of grace when offline.

On first start, pick your music folders. Google Drive and OneDrive can be added in **Settings › Library & folders**.

To control your PC from the phone, see [PC & phone link](#link).

<a id="window"></a>
## The window

Every page shares the title bar, the navigation pane, the front panel and the meter bridge. Close the pane to a rail of icons with the toggle in the title bar; in a narrow window it folds by itself.

### Front panel

<picture><source media="(prefers-color-scheme: dark)" srcset="img/front-panel-dark.webp"><img src="img/front-panel-white.webp" alt="Front panel in the Hi-fi look, White theme" ></picture><br><sub>The front panel in its Hi-fi look: solid keys and one output display with a level meter. Choose Classic or Hi-fi in Settings › Appearance.</sub>

- **Left**: the cover and track. Right-click the cover for its cover style.
- **Middle**: Shuffle, Previous, Play/Stop, Next, Repeat (queue or one track) and the seek bar. Hover the bar for a time bubble; drag to seek.
- **Right**: the output window shows the tap, what is streamed, the DAC's rate with its rate light, and a verdict lamp: **Bit-perfect**, **Bit-exact**, **Adapted**, **Mixed by Windows** or **Refused**. Click the tap badge for the [quick tap menu](#tapmenu), the device name to change output, and **Queue** to open the Queue.

### Keyboard

| Key | What it does |
|---|---|
| `Space` | Play or stop |
| `←` `→` | Seek 5 seconds back or ahead |
| `PgUp` `PgDn` | Previous or next track |
| `C` (hold) | Hold to compare: hear the music without the chain, at the same loudness |
| `Ctrl`+`M` | Switch to the mini player and back |
| `Alt`+`←`, mouse Back | Back to the page before |

The keyboard's media keys, Windows' media pop-up and the buttons under the taskbar thumbnail also work.

<a id="library"></a>
## Library

Home, Albums, Artists, Tracks, Composers, Works, Performers, Genres, Labels, Folders, Tags, History and Playlists are in the navigation pane. Music can come from folders on this PC, network shares, and Google Drive or OneDrive; an album kept both here and in the cloud shows as one card.

<img src="img/real-home.webp" alt="Home page with library figures, quick play, moods and recently added albums" ><br><sub>`Real` Home on a library of 803 albums from this PC and Google Drive: library figures, Quick play, For moments (Focus, Relax, Working, Studying, Sleep) and Recently added. **Edit Home** picks what it shows: see [Home and Edit Home](#home).</sub>

<img src="img/real-albums.webp" alt="Albums grid with real album covers" ><br><sub>`Real` Albums. Sort, Focus (such as CUE albums or Hi-res) and Shuffle sit above the grid; covers ahead of the scroll are read while the grid rests.</sub>

### Album covers

An album's cover is a cover-named picture, AlbumArt, a picture named as its folder, or the folder's only picture. A cloud track with no picture of its own shows its album's cover everywhere: the Queue, the front panel and Playing.

Albums with no cover can get one from the internet. The steps are in [Find album covers online](#covers), below.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/covers-chooser-dark.webp"><img src="img/covers-chooser-white.webp" alt="Choose cover window with three candidates" ></picture><br><sub>Choose cover: three candidates with their year, country, tracks and format, or **None of these**.</sub>

### Cloud drives, shares and CUE albums

- **Google Drive and OneDrive** are read by the app itself, read-only, with your own sign-in. FLAC and WAV play as they arrive; keep played tracks up to a size you choose, or keep nothing. A cloud album's folder line starts with the cloud icon and its path from the drive's name.
- **Network shares** and folders synced by OneDrive, Dropbox, iCloud Drive or Box work as library folders. A share that drops never freezes the window.
- **CUE albums**: a one-file album with a `.cue` sheet lists and plays as its tracks. An old sheet whose names cannot be read gets a **Read as** language choice (Chinese, Japanese, Korean and more).
- **Wander** plays on with a similar album when the queue ends.

<a id="continue"></a>
### Continue on other devices `New`

In **Settings › Library & folders › Other devices**, off until you turn it on. This PC keeps a small note of what it plays in your own Google Drive (hidden app data) or OneDrive (the app's folder). Home then shows **Continue from** your phone or another PC, with **Play here** to play this PC's copy from that track. Allow each place with **Allow notes…**; stop it with **Stop notes here**.

<a id="home"></a>
## Home and Edit Home

Home is the first page, made of sections you choose and order. Each device keeps its own Home, and nothing about it leaves the PC unless you save it to a file. Open **Edit Home** to change it: every change shows on Home at once, with no OK or Cancel.

### What Home shows

| Section | What it holds |
|---|---|
| Your library | Counts of albums, artists, tracks, composers, works, performers, genres, labels and plays, with Library at a glance, Listening stats and Library Maintenance (PC only) |
| Continue listening | Where you left off on this device, with Play |
| Continue from another device | What your phone or another PC was playing, with **Play here** (see [Continue](#continue)) |
| Quick play | Up to four keys: Shuffle favourites, Shuffle library, New arrivals, Rediscover, Top tracks mix |
| For moments | Focus, Relax, Working, Studying and Sleep, made from your genres and shuffled |
| Album rows | Recently played, Recently added, Most played, Favourites, Never played, Not played for a year, Favourites not played lately |
| Your top tracks | This month's five most played tracks, else all time's |
| Favourite artists | A row of the artists you marked |

<picture><source media="(prefers-color-scheme: dark)" srcset="img/home-personalized-dark.webp"><img src="img/home-personalized-light.webp" alt="Home in the Personalized layout, White" ></picture><br><sub>Home, Personalized: Your library, Continue, Quick play, For moments, Recently played, top tracks and favourite artists.</sub>

### Personalize Home, step by step

1. **Open Edit Home.** On the PC press **Edit Home** in Home's title row; a panel opens on the right with Home still in view. On the phone tap **⋮ › Edit Home** on Home.
2. **Start from a preset.** **Classic** (albums first, as Home was), **Personalized** (tracks, artists and mixes, the first start's layout) or **Quick play** (shuffles first, then your rows). On the phone, **Audiophile** puts a Signal path card first, then Hi-Res, DSD, Best dynamic range and CUE album rows; on the PC it shows "Coming". A preset replaces the list and the row style; your Quick play keys stay.
3. **Pick the album row style.** PC: One row, Two rows, List or Sideways. Phone: Grid of 4, Grid of 6, List or Carousel. One style applies to every album row.
4. **Show, hide and reorder sections.** Each section has a switch. To move one, drag its handle (on the phone, hold the handle, then drag); an amber line shows where it lands. On the PC `Alt`+`↑` / `Alt`+`↓` or the row's right-click **Move up** / **Move down** do the same. A hidden section stays in the list, greyed.
5. **Choose the Quick play keys.** While Quick play is shown, tick 1 to 4 kinds; Home shows them in the order you ticked them.
6. **Add a section** brings back a hidden one. **Reset** returns to the first start's layout.
7. **Move a layout between devices.** **Save to a file…** writes `atheria-home-layout.txt`; **Load…** on the other device reads it. The phone and the PC read each other's files, each taking its nearest row style.
8. Close the panel with **×** or `Esc`. Everything is already kept.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/home-edit-panel-dark.webp"><img src="img/home-edit-panel-light.webp" alt="Edit Home panel, White" ></picture><br><sub>Edit Home on the PC: Start from, Album rows, and the sections with their handles and switches.</sub>

<table>
<tr><td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="img/home-classic-dark.webp"><img src="img/home-classic-light.webp" alt="Home in the Classic layout, White" width="100%"></picture><br><sub>The Classic preset: album rows first.</sub></td><td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="img/home-edit-dark.webp"><img src="img/home-edit-light.webp" alt="Home with the Edit Home panel open, White" width="100%"></picture><br><sub>Edit Home open over Home: each change shows behind it at once.</sub></td></tr>
</table>

<a id="covers"></a>
## Find album covers online

An album with no picture in its files or beside them can take its cover from the internet. Atheria sends only the artist and album name: first to MusicBrainz, whose sure match gives its front cover from the Cover Art Archive, then to Apple's iTunes search when MusicBrainz finds nothing sure. Covers found are kept in Atheria's own cover cache, so your music folders are never changed unless you ask.

### Step 1. Turn on the switch, or look up one album

To have albums looked up by themselves, open **Settings › Library & folders** and turn on **Find missing covers online** under **COVERS**. It is off at first; while it is off nothing is sent, except when you ask for one album or press Find all.

To look up a single album at any time, right-click its card on **Albums** (or open the album) and choose **Find cover online**. This works with the switch off too.

<img src="img/oc-1-switch.webp" alt="Settings, Library and folders, Covers group with the Find missing covers online switch on" ><br><sub>Settings › Library &amp; folders › COVERS: the switch and what leaves this PC.</sub>

### Step 2. See what was found

<img src="img/oc-2-grid.webp" alt="Albums grid: two albums with found covers, two tagged CHOOSE COVER, one with no cover" ><br><sub>Albums after a look-up. A sure match shows its cover at once (Sunday at the Village Vanguard, Blue Train). Albums with several matches carry a **CHOOSE COVER** tag (Spirited Away, Kind of Blue). Satie &amp; Compagnie was not found.</sub>

### Step 3. Choose a cover when several match

Click the **CHOOSE COVER** tag, or right-click the album and pick **Choose cover…**. The chooser shows each candidate with its title, artist, year, country, number of tracks and format (CD, 12" vinyl and so on).

- Click the cover that is your edition. It is taken at once, and **Next album to pick** takes you to the next one waiting.
- **None of these** turns them all down; the album is not looked up again by itself.
- On **Albums**, **Focus › Cover to pick** lists every album waiting for your choice, and **Missing cover** lists those with none.

<table>
<tr><td width="50%" valign="top"><img src="img/oc-4-menu-pick.webp" alt="Album right-click menu with Find cover online and Choose cover" width="100%"><br><sub>An album waiting for a pick: **Choose cover…**</sub></td><td width="50%" valign="top"><img src="img/oc-5-chooser.webp" alt="Choose cover window with three candidate covers of Kind of Blue" width="100%"><br><sub>The chooser: three editions of Kind of Blue.</sub></td></tr>
</table>

### Step 4. Nothing right? Search with other words

When the album was not found, or you turned its covers down, the album page offers **Search with my own words…**. The chooser opens with the artist and album name in a search box: shorten the title, drop "Remastered" or "Deluxe Edition", or try another artist's name, then press **Search** (**Search again** in a chooser that already has candidates). Only the words you type are sent, and they are not kept.

<img src="img/oc-6-search.webp" alt="Choose cover window with the Search with other words box" ><br><sub>Search with other words, at the foot of the chooser.</sub>

### Step 5. Keep it in the folder, or take it away

An album showing a cover found online has two more entries, on its right-click menu and its page:

- **Save cover into folder** writes the cover beside the album's files as `cover.jpg`, so other players see it too. It never writes over a picture already there, and it is greyed for an album in Google Drive or OneDrive.
- **Remove found cover** takes the cover away; the album is not looked up again by itself.

<img src="img/oc-7-album.webp" alt="Album page of Blue Train with its found cover and Save cover into folder" ><br><sub>The album page with its found cover, and **Save cover into folder** at the end of the row.</sub>

<img src="img/oc-3-menu-found.webp" alt="Album right-click menu with Find cover online, Save cover into folder and Remove found cover" ><br><sub>The menu of an album whose cover was found.</sub>

### Step 6. Do the whole library at once with Find all

Open **Albums › Manage library › Find missing covers…**. Library Maintenance opens on its **Covers** tab, listing the albums with no cover and those waiting for a pick.

- **Find all** looks them up one after another, a few seconds each, while you keep using the app. Sure matches are taken; the rest wait under **TO PICK** with **Choose cover…** beside them.
- The progress line reads like "Covers: 23 of 87 · 15 found · 4 to pick · 4 not found", with **Pause**, **Continue** and **Stop**.
- Albums already decided are passed over. Tick **Look again at not found** to ask again for albums nothing was found for before.
- For Google Drive and OneDrive albums, Find all first checks which of them already have a cover of their own, without downloading the tracks.

<img src="img/oc-8-covers-tab.webp" alt="Library Maintenance Covers tab with Find all under way" ><br><sub>Library Maintenance › Covers, with Find all under way.</sub>

Privacy: only the artist and album name (or the words you type) leave your PC. MusicBrainz is asked at most once a second and Apple at most once every three seconds. No file, path or account is sent.

<a id="playing"></a>
## Playing page

Playing shows the track large: the cover in your chosen style, the now playing card with time, tap and rate, the seven-stage chain row, and Up next. The artist's name opens the artist, and "from *album*" opens the album. Add to favourites sits under the cover.

### Cover styles `New`

Pick a style on the cover's right-click menu or in **Settings › Playing**. Discs and reels turn only while the music plays and stop where they are on Stop; nothing moves when Windows' "Show animations" is off.

| Style | What it shows | Its own options |
|---|---|---|
| Cover | The square cover |   |
| Vinyl | Cover as the record's label | Record label (cover, or archival label printed from tags), Record speed, Vinyl surface noise |
| Sleeve and vinyl | Record half out of its sleeve |   |
| CD | Rainbow sheen |   |
| Full cover | Edge to edge, the cover's hue carried across the page |   |
| Photo prints | A stack of prints |   |
| Open reel | Reels and live VU meters, the cover printed on the hubs | Tape hiss |
| Cassette | The tape in its deck | Cassette label (cover, or handwritten paper label), Tape hiss |
| Portable CD | Cover on the disc | Portable CD colour |

**Disc speed** sets how long a turn takes (12, 20 or 30 s, or Real speed with its Record speed).

<table>
<tr><td width="50%" valign="top"><img src="img/deck-reel-dark.webp" alt="Playing page with the Open reel deck, Dark theme" width="100%"><br><sub>Open reel, Dark. The HISS key lights while tape hiss plays.</sub></td><td width="50%" valign="top"><img src="img/deck-vinyl-paper.webp" alt="Playing page with the Vinyl deck, Paper theme" width="100%"><br><sub>Vinyl, Paper, with the SURFACE key on the plinth.</sub></td></tr>
<tr><td width="50%" valign="top"><img src="img/deck-cassette-white.webp" alt="Playing page with the Cassette deck, White theme" width="100%"><br><sub>Cassette, White.</sub></td><td width="50%" valign="top"><img src="img/deck-cd-dark.webp" alt="Playing page with the Portable CD, Dark theme" width="100%"><br><sub>Portable CD, Dark.</sub></td></tr>
</table>

### Deck noise: tape hiss and vinyl surface `New`

The engine can add the hiss of tape to the Open reel and Cassette, and the surface noise of a record to the Vinyl. Nothing is added with any other style.

- Click the deck's **HISS** or **SURFACE** key to turn it on at the level kept, or off. Its amber lamp shows it is on; the L, M, H lamps show the level.
- Right-click the key, hold it half a second, or click the level lamps for **Off**, **Light** (−66 dBFS), **Medium** (−63 dBFS) or **Heavy** (−60 dBFS).
- **Settings › Playing** has the fine level, and for the Vinyl its **Crackle**, shown as the ticks per second that play.
- While it plays, the delivery reads "Not bit-exact". It is greyed while a DSD file plays as it is, and on a Wi-Fi player.

<img src="img/noise-menu-white.webp" alt="Vinyl surface level menu: Off, Light, Medium, Heavy" ><br><sub>The SURFACE key's level menu on the Vinyl.</sub>

### Seek bar waveform `New`

In **Settings › Playing › Seek bar**, **Waveform** shows how loud the track is along its length, drawn as 960 thin bars on a seek bar that grows with the window.

- **Waveform for cloud tracks** measures a cloud track from its stream as it plays; no copy is kept.
- **Complete in the background** fetches the parts a play did not bring, at most 300 MB an hour and 1 GB a day, paused on a metered connection.
- **While playing high rates**: **Measure slowly** during play, or **Wait for Stop** for the safest sound.

<img src="img/settings-playing-white.webp" alt="Settings, Playing page with cover style tiles, vinyl surface, disc speed and seek bar" ><br><sub>Settings › Playing: the nine style tiles, Record label, Vinyl surface with Surface and Crackle, Disc speed and Seek bar.</sub>

<a id="queue"></a>
## Queue and playlists

Open the Queue with **Queue** on the front panel. Every row has a cover. Albums played together show a header over their tracks; in a mixed queue each row shows the track first and its album after it, on one line. Drag the panel's left edge to widen it.

- **Add files…** and **Add folder…** read CUE sheets too.
- **Save as playlist…** keeps the queue as a playlist. Right-click a row, an album or the track playing for **Add to a playlist** or **New playlist…**.
- **Wander**, at the top, plays on with a similar album when the queue ends. It passes over DSD-only albums.
- **Gapless between files** (Settings › Playback, off at first) plays one file into the next with no gap when their formats match. A file at another rate, or native DSD, opens with a short gap; tracks of one CUE file always play on.

<img src="img/add-playlist-white.webp" alt="Add to a playlist menu from a Queue row" ><br><sub>Add to a playlist, from a Queue row.</sub>

<table>
<tr><td width="50%" valign="top"><img src="img/queue-album-dark.webp" alt="Queue of two albums with headers and a cover on every row, Dark theme" width="100%"><br><sub>Two albums played whole, in Dark: each album's header over its tracks, a cover on every row. The cloud icon marks a cloud track not yet kept.</sub></td><td width="50%" valign="top"><img src="img/queue-mixed-paper.webp" alt="Mixed queue, one line per track with its album, Paper theme" width="100%"><br><sub>A mixed queue in Paper: one line per track, the track first and its album after it.</sub></td></tr>
</table>

<a id="sound"></a>
## Sound Personalization

Open **Sound Personalization** from the navigation pane. At the top are the presets; under them the signal chain, a click on any stage opening its controls; the Output card shows the tap, filter, modulator, device and meters.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/sound-dark.webp"><img src="img/sound-white.webp" alt="Sound Personalization page, White" ></picture><br><sub>Presets, the Oversample, Quantize and Output cards, then the signal flow from Input to Output.</sub>

### Presets and Hold to compare

Five built-in presets (**Direct**, **Pure DSD256**, **IEM room**, **AI remaster**, **R-2R NOS**) and up to eight of your own. Once a setting differs, the preset reads "· modified" with **Save**; **+ New** keeps the settings under a new name. Right-click one of yours to rename or delete it.

**Hold to compare** (or hold `C`) bypasses Input to Harmonics and plays at the chain's loudness, so you hear what the chain does without it being louder.

### The seven stages

| Stage | What it does | Controls |
|---|---|---|
| 0 Input | Headroom before processing, in 64-bit float with a peak guard | Headroom −9 to 0 dB |
| 1 Spatial | Moves the sound out of your head for headphones and IEMs | Crossfeed, Speaker angle 20° to 60°, Room reflections, BRIR room and its wet mix |
| 1b Headphone EQ | Corrects your headphones with an AutoEQ or Equalizer APO ParametricEQ.txt | Load, Curve (AutoEQ or APO), Safe preamp, band editor, Compare |
| 2 Harmonics | High-frequency harmonic restorer | Intensity |
| 3 Oversample | Polyphase sinc oversampler; Total taps shows the filter length for the chosen tap | Tap, Filter |
| 4 Quantize | CRFB delta-sigma modulator for the DSD taps | 5th or 7th order, Native DSD |
| 5 Output | Device, DAC window, verdict, buffer and true-peak meters | Device, Meters |

<table>
<tr><td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="img/stage-spatial-dark.webp"><img src="img/stage-spatial-white.webp" alt="Spatial stage controls with soundstage picture" width="100%"></picture><br><sub>Spatial: crossfeed, speaker angle and room, beside the soundstage picture.</sub></td><td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="img/stage-eq-dark.webp"><img src="img/stage-eq-white.webp" alt="Headphone EQ stage" width="100%"></picture><br><sub>Headphone EQ with a loaded profile.</sub></td></tr>
<tr><td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="img/stage-oversample-dark.webp"><img src="img/stage-oversample-white.webp" alt="Oversample card with taps and filter" width="100%"></picture><br><sub>Oversample: the seven taps and the filter.</sub></td><td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="img/stage-quantize-dark.webp"><img src="img/stage-quantize-white.webp" alt="Quantize and Output cards with true-peak meters" width="100%"></picture><br><sub>Quantize and Output, with the stereo true-peak meters.</sub></td></tr>
</table>

<a id="taps"></a>
### Output taps

| Tap | Sends | From a 44.1 kHz track | From a 96 kHz track |
|---|---|---|---|
| A | Native PCM, the track's own rate | 44.1 kHz | 96 kHz |
| B | Hi-res PCM 2x | 88.2 kHz | 192 kHz |
| C | Hi-res PCM 4x | 176.4 kHz | 384 kHz |
| D | DXD 8x | 352.8 kHz | 768 kHz |
| E | DSD64 over DoP | 2.8224 MHz | cannot carry 96 kHz |
| F | DSD128 over DoP | 5.6448 MHz | 6.144 MHz |
| G | DSD256 over DoP | 11.2896 MHz | 12.288 MHz |

### Filters

The filter applies to every oversampled tap (B to G). All three are linear-phase sinc filters; they differ in where and how steeply they cut. Figures are for 44.1 kHz input.

| Filter | First stage | Flat to | Delay | Use it when |
|---|---|---|---|---|
| Standard | 207 taps | 20 kHz | 1.34 ms | The default; light on the CPU |
| Brick-wall | 865 taps | 21 kHz | 5.08 ms | No image left above Nyquist; best value for hi-res files |
| Extreme | 8993 taps | 21.95 kHz | 51.2 ms | A 100 Hz transition; heaviest, best at 44.1 and 48 kHz |

### Native DSD

With **Native DSD** off (the default), a DSD file is decoded and modulated afresh on the DSD tap of its own rate, through every stage. With it on, the file goes to the DAC as it is, bit-perfect over DoP, and no stage touches it. A flip while playing takes effect at once.

### Meters

**Stereo true peak** shows IN and OUT for left and right in 1 dB segments, amber from −6 and red from −3 dBTP, with the badge **CLEAN**, **NEAR** or **CLIPPED ×N** (click to reset). They now work for a Wi-Fi player too. The **Meters** switch turns them off.

<a id="output"></a>
## Output

**Settings › Sound & output** lists the output devices (ASIO and Windows audio), the Wi-Fi players and speakers, and Native DSD. Each device says how it is sent: exclusive, shared by Windows, or PCM only.

- **USB DAC over ASIO** carries every tap, DSD as DoP. The driver stays open 10 s after a Play, so the next track at the same rate starts without a relock.
- **Windows audio (WASAPI)** carries PCM.
- **Bluetooth** plays at 48 kHz; Windows picks the codec, and it is never bit-perfect.
- **Wi-Fi players and Google Cast speakers** (off at first): UPnP/DLNA streamers and Cast speakers join the picker with their volume, the cover and their own buttons. Cloud tracks stream to them as they arrive.

### The rate light

A lamp before the DAC's rate lights in the colour Chord's DACs use:

🔴 44.1 🟠 48 🟡 88.2 🟢 96 🔵 176.4 🔵 192 🟣 352.8 🟣 384 🟣 705.6 🟣 768 ⚪ DSD

<img src="img/sound-output-white.webp" alt="Settings, Sound and output with devices and Wi-Fi players" ><br><sub>Settings › Sound &amp; output: devices, then Wi-Fi players and speakers.</sub>

### Quick tap menu

Click the tap badge in the front panel's output window, or on Playing, for the seven taps without leaving the page. A tap the output or the track cannot carry is greyed.

If the DAC refuses a tap (DSD256 on a DAC that takes DSD128 at most), the music steps down to the highest tap it takes, and a notice says so for 5 seconds.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/tap-menu-dark.webp"><img src="img/tap-menu-white.webp" alt="Quick tap menu, Tap A to Tap G" ></picture><br><sub>The quick tap menu, Tap G ticked.</sub>

<a id="look"></a>
## Appearance

**Settings › Appearance** (called Look before) holds the theme and every look choice, each with a small live example.

- **Theme**: As Windows, White, Dark or Paper.
- **Theme Accent**, per theme: White has Lapis or Sand; Dark has Lapis, Matcha, Amaryllis, Teal or Sand; Paper has Matcha, Bright matcha, Deep matcha or Sand. White also has the **Tap menu row** look.
- **Surface** `New` : Flat, or **Materials**: paper, stone, porcelain, wood and solid keys (Paper); cotton paper, marble, porcelain (White); slate, basalt, tenmoku (Dark). Under Materials pick a Preset, each material, the Texture strength, and how large covers hang (Print, or an Oak, Walnut or Gilt frame).
- **Front panel**: Classic or Hi-fi.
- **Album cover background**: the playing cover, blurred, behind every page, with a **Card background** strength.
- **Accent follows the rate light**: the accent takes the colour of the rate sent to the DAC.
- **Interface size** `New` : Auto (larger as the window grows past 1600 × 900, up to 200 %), or 100, 125, 150 or 200 %.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/appearance-dark.webp"><img src="img/appearance-white.webp" alt="Settings, Appearance page, White" ></picture><br><sub>Settings › Appearance: Theme &amp; Layout, then Mini player.</sub>

<table>
<tr><td width="50%" valign="top"><img src="img/materials-albums-dark.webp" alt="Albums with the Materials surface, Dark" width="100%"><br><sub>Materials in Dark: slate ground and basalt slabs.</sub></td><td width="50%" valign="top"><img src="img/materials-playing-white.webp" alt="Playing with the Materials surface, White" width="100%"><br><sub>Materials in White: cotton paper and marble.</sub></td></tr>
</table>

<a id="mini"></a>
## Mini player

Press `Ctrl`+`M`, or the key beside Minimise, to shrink the window to the mini player and back. In Settings › Appearance › Mini player choose its style (Plain, Portable CD or Vinyl), its Motion (Interactive turns the disc and lets you drag the tone arm; Still moves nothing), **Always on top** and **Glass**. Its Queue key opens the Queue beside it.

<table>
<tr><td width="33%" valign="top"><img src="img/mini-vinyl-queue-white.webp" alt="Mini player Vinyl with the Queue beside it" width="100%"><br><sub>Vinyl with the Queue beside it.</sub></td><td width="33%" valign="top"><img src="img/mini-cd-dark.webp" alt="Mini player Portable CD" width="100%"><br><sub>Portable CD.</sub></td><td width="33%" valign="top"><img src="img/mini-plain-dark.webp" alt="Mini player Plain" width="100%"><br><sub>Plain.</sub></td></tr>
</table>

<a id="link"></a>
## PC & phone link

In **Settings › PC & phone link**, off at first and on private networks only.

- **Phone link**: turn on "Let Atheria on your phone control this PC". On the phone, open Play on › Pair a PC and scan the QR code or type the code; a code lasts five minutes. Paired phones are listed with Remove.
- A paired phone's **Control PC** shows the PC's Now playing and Albums, and works its queue, sound, playlists, volume, Wander, sleep timer and Headphone EQ switch. It can wake a sleeping PC, and **Copy to this phone** copies a PC album exactly.
- **Phone remote**: any phone's browser opens the address shown and types the PIN.
- While this PC is muted, a phone cannot raise its volume.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/phone-link-dark.webp"><img src="img/phone-link-white.webp" alt="PC and phone link settings with QR code" ></picture><br><sub>The QR code and code for pairing, paired phones, and the phone remote.</sub>

<a id="android"></a>
## The Android app

The phone runs the same engine as the PC and shares its library, queue, cloud and Wi-Fi code. The bottom bar keeps the playing track in view; the side panel (☰) holds Theme, Sleep timer and the main pages.

<table>
<tr><td width="33%" valign="top"><img src="img/and-home-dark-p.webp" alt="Android Home, Dark" width="100%"><br><sub>`Real` Home: Continue listening, Continue from your PC, Recently played.</sub></td><td width="33%" valign="top"><img src="img/and-albums-white-p.webp" alt="Android Albums, White" width="100%"><br><sub>`Real` Albums with sources, Sort and Focus.</sub></td><td width="33%" valign="top"><img src="img/and-album-dark-p.webp" alt="Android album page" width="100%"><br><sub>`Real` An album: Play now, Shuffle, Play next, Add to queue.</sub></td></tr>
<tr><td width="33%" valign="top"><img src="img/and-playing-dark-p.webp" alt="Android Playing with waveform seek bar" width="100%"><br><sub>`Real` Playing, with the waveform seek bar and DR.</sub></td><td width="33%" valign="top"><img src="img/and-sound-dark-p.webp" alt="Android Sound sheet" width="100%"><br><sub>`Real` Sound: presets, output, the 7-stage chain.</sub></td><td width="33%" valign="top"><img src="img/and-home-white-p.webp" alt="Android Home, White" width="100%"><br><sub>`Real` Home in White.</sub></td></tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/and-albums-dark-l.webp"><img src="img/and-albums-white-l.webp" alt="Android Albums sideways" ></picture><br><sub>`Real` On its side the phone shows twice the covers a row, on its own Albums and on Albums on the PC.</sub>

### Output and taps

- Android's own audio: speaker, wired headphones, Bluetooth, or a USB DAC as PCM.
- **USB exclusive** (Settings › Sound & output, off at first): the app drives the USB DAC with its own driver, bit-perfect, at full scale. DSD64 to DSD256 over DoP play on this route only.
- Give your DAC a name of your own: its page has **Rename** and **Use the DAC's own name**. `New`
- **Gapless between files** `New` ; a G sign on Playing shows it is on. A call or another app taking audio lets the output go.
- Wi-Fi players and Google Cast speakers under **Play on**.

### New on the phone

- **Audiophile Home**: a Home preset with a Signal path card, then Hi-Res, DSD, Best dynamic range and CUE album rows. Pick it in Edit Home.
- **Sleep timer** and **Theme** in the side panel.
- **Interface size** 80, 90, 100 or 110 %, for DAPs with small screens.
- **Theme Accent** per theme, including Aqua on White, and a **Materials** surface.
- **Favourite icon**: a heart, a thumbs-up or a tea cup.
- A time bubble over the seek bar while you drag it.

### Home-screen widgets

The widgets follow the app's theme and accent. **Settings › Appearance › Widget background** chooses App theme or Glass. `New`

<table>
<tr><td width="33%" valign="top"><img src="img/widget-cassette.webp" alt="Cassette widget" width="100%"><br><sub>Cassette</sub></td><td width="33%" valign="top"><img src="img/widget-record.webp" alt="Record widget" width="100%"><br><sub>Record</sub></td><td width="33%" valign="top"><img src="img/widget-reel.webp" alt="Open reel widget" width="100%"><br><sub>Open reel</sub></td></tr>
<tr><td width="33%" valign="top"><img src="img/widget-cd.webp" alt="CD widget" width="100%"><br><sub>CD</sub></td></tr>
</table>

<table>
<tr><td width="50%" valign="top"><img src="img/widget-player.webp" alt="Player widget" width="100%"><br><sub>Player</sub></td><td width="50%" valign="top"><img src="img/widget-pc.webp" alt="PC control widget" width="100%"><br><sub>Control PC</sub></td></tr>
</table>

Not on the phone yet: Convert to disk, BRIR rooms, and a volume of its own on USB direct.

<a id="settings"></a>
## Settings map

| Section | What is there |
|---|---|
| Playback | Real-time audio, Performance mode (which CPUs), Parallel Execution, Gapless between files |
| Sound & output | Output device, Rescan audio devices, Wi-Fi players, Native DSD |
| Library & folders | Library folders, Google Drive, OneDrive, Other devices (Continue), Backup |
| Appearance | Theme, Theme Accent, Surface, Front panel, Album cover background, rate-light accent, Interface size, Mini player |
| Playing | Cover style, Disc speed, labels, deck noise, Seek bar and waveform |
| PC & phone link | Phone link, paired phones, Phone remote |
| Log | The engine's and the clouds' records, filtered by All, Cloud or Output; Copy and Clear |
| About | Licences, version and build; the build chip opens What's new |

<picture><source media="(prefers-color-scheme: dark)" srcset="img/settings-index-dark.webp"><img src="img/settings-index-white.webp" alt="Settings index" ></picture><br><sub>The Settings index: each row says how things stand.</sub>

<a id="help"></a>
## Troubleshooting

| You see | What to do |
|---|---|
| The verdict reads **Mixed by Windows** or **Adapted** | Choose the DAC's ASIO entry, or a WASAPI exclusive one, in Settings › Sound & output. |
| DSD256 stutters now and then | In Settings › Playback turn on Real-time audio and Parallel Execution; try the Standard filter; watch Dropouts and Late in the meter bridge. |
| A tap stepped down with a notice | The DAC does not take that tap. It comes back on a DAC that does. |
| Play says the DAC "isn't answering" | A DAC just plugged in is retried for about 3 s. Replug it, or pick it again in the device list. |
| An AutoEQ file was refused | Use the ParametricEQ.txt, not GraphicEQ.txt, with up to 20 filters, the same for both ears. |
| The HISS or SURFACE key is greyed | Deck noise does not play with native DSD or on a Wi-Fi player. |
| The window is cramped on a small screen | Set Interface size to 100 %, and close the navigation pane to its rail. |
| A test build says it will stop | Install the newest tester build; your library and settings are kept. |

For a report, open the build number in the title bar and press **Copy build info**, and copy the Log from Settings › Log; e-mail addresses and sign-in secrets are masked there.

---

Atheria Studio 2.0 user manual · edition of 5 December 2026 · ASIO® is a trademark of Steinberg Media Technologies GmbH.
