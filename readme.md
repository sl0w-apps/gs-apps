# G's Apps user guide

G's Apps are three apps for your BMW's iDrive 7 screen:

- **G's Dash**: your driver display, on the center screen, the instrument cluster and the head-up display (HUD)
- **G's Music**: what your phone is playing, full screen, with album art and synced lyrics
- **G's TV**: video while parked (experimental)

This page is static: it doesn't send or store anything. G's Dash's **Help** page has a QR code back to it.

**Contents**

1. [Getting started](#getting-started)
2. [G's Dash](#gs-dash)
3. [G's Music](#gs-music)
4. [G's TV](#gs-tv)
5. [Troubleshooting](#troubleshooting)
6. [Questions](#questions)
7. [Getting help](#getting-help)

---

## Getting started

### What you need

- A BMW with an iDrive 7 head unit and the **Store** installed. Setting up the Store is a one-time job with a PC; see
  [the Store's instructions](https://github.com/robertnisipeanu/mgu-store#requirements).
- Internet in the car, to activate, and for lyrics, artwork and video. See [Get the car online](#get-the-car-online).
- Your order code (it looks like `ABCD-2345`).

Optional tools from the Store add more:

| Tool | What it adds | Where to find it in the Store |
| --- | --- | --- |
| **Cluster renderer** | Anything in the instrument cluster or the HUD: theme dials, logo, lyrics, video | The built-in `robertnisipeanu/idrive-apps` source |
| **Maps on cluster** | The CarPlay map in the cluster and the HUD | The built-in `robertnisipeanu/idrive-apps` source |
| **G's Helper** | One-tap fixes on G's Dash's Help page, and your settings kept through a reinstall | `sl0w-apps/gs-apps` |
| **G's TV Mirroring** | Your iPhone's screen in G's TV | `sl0w-apps/gs-apps` |

### Install

1. In the Store, open **Settings** and add the source `sl0w-apps/gs-apps` (Releases).
2. Install **G's Dash**, **G's Music** and **G's TV**.
3. Install any optional tools you want from the table above. A tool marked *Restart pending* starts working after a
   head-unit restart (Store: **Settings**, **Restart head unit**).

Updates show up in the Store and never install on their own. Open **Installed** and tap **Update** or **Update all**.

### Get the car online

The apps get their internet from the Store. In the Store, open **Settings**, **Wi-Fi** and join a network. Your phone's
hotspot works. The Store shows **Online** once it's connected. G's Dash's **Options** page also shows **Online** or
**Offline** at the top.

### Activate

1. Get the car online (above).
2. Open any of the apps. The activation screen appears and reads the car's VIN by itself.
3. Type your order code and press **Activate**.

The app starts as soon as it's licensed. One code covers all three apps on one car, so the other two start without
asking. The license doesn't expire, and after activation the apps work without internet.

**Where's my code?** It comes by email shortly after your order confirmation. If you can't find it, open the
activation code page linked in your order confirmation and enter your order number and the email or phone number you
used at checkout.

**No code yet?** Scan the QR code on the activation screen with your phone to buy one.

---

## G's Dash

### Getting around

G's Dash opens on **Drive**. Swipe left or right to change page:

| Page | What it shows |
| --- | --- |
| **Favorites** | Up to eight favorite themes. Tap one to switch to it, tap **+** to add the theme that's on now, and tap **x** to take one off. |
| **Drive** | Shift lights, gear, revs, speed, drive mode, oil and coolant, and a panel (G-meter, music or your logo) |
| **Warm-up** | Oil and coolant coming up to temperature |
| **G-force** | The G-meter and your peaks. Hold a finger still on it to reset the peaks. |
| **Tires** | Pressures and temperatures, when the car reports them |

Tap the gear on Drive to step through your favorite themes.

Tap the **G** for **Options**. Every Options page has a **Dash** button (top right) back to the dash.

| Options | What it's for |
| --- | --- |
| **Theme** | Pick a theme and its color, favorites, driving modes and ambient light |
| **Cluster & HUD** | What the instrument cluster and the HUD show |
| **Logo** | Your logo on the home-screen widget, the cluster and Drive's panel |
| **Engine & warm-up** | Redline, shift point, warm-up temperatures, fuel tank size, G-meter scale, Max speed and Max rpm |
| **Units** | Speed, temperature and pressure units, the gear display and the time zone |
| **Panel** | One tap steps Drive's panel: G-meter, Music, Logo |
| **Help** | This guide, fixes for the cluster and HUD, and reset |

**Enabled** (top of Options) turns G's Dash off in the car without removing it. Off, the cluster, the HUD and the
ambient light are all the car's own: G's Dash draws nothing there, and G's Music and G's TV stay off the cluster and the
HUD too. The dash on the center screen still works. Turn it back on in the same place.

### Themes

Open **Options**, **Theme**:

- Tap a card to switch to that theme at once.
- Star a theme to add it to Favorites (eight at most).
- Where a theme has colors, pick one on the Theme card.

Each theme styles the center screen, the cluster and the HUD together. Cards marked **FULL** draw the whole cluster,
the middle included. The others draw both sides of the cluster and leave a soft window in the middle for the car's map,
the logo, lyrics or G's TV. The car's own readouts around its map stay hidden.

| Theme | Style | Whole cluster |
| --- | --- | --- |
| Colors | The car's own stock dials in one of nine colors | No |
| M Style, GT, Digital '84, Sim Racing, Lumen, Pixel, Vector | Sports, race, retro digital, sim racing, glow, pixel art, vector lines | No |
| Desktop '98, Pocket, Heist, Arcade, Pod '04, iDrive CCC | A 90s desktop, a pocket console, a getaway, a coin-op racer, a music player, the first iDrive | No |
| Tuner, Vinyl | 90s tuner dials; the music first (artwork, lyrics, a turntable speedometer) | No |
| LCI 2 | A late M car's race display round the map: the speedometer's blue chevron and the tach's red one by the cluster's edges, the speed and gear inside them | No |
| GT3, E46, Jet, Group C, Agent, Synthwave, LCI | A GT3 race dash, the E46's orange dials, a fighter jet, an 80s endurance racer, a spy car's gadget dashboard, an 80s neon night drive, a late M car's curved display (the G-meter in a blue hexagon, the gear huge, the revs as a slanted red band) | Yes, switchable |
| Apex, Dials, RPG, Blueprint | A modern sport cluster, five classic gauges, a role-playing game's menu, an engineering drawing | Always |
| LCI 3 | The M View hex across the whole cluster: a navy plate, the gear with its program beside it, a blue speed line and a red rev band | Always |
| Prototype, Touring, MCF1, E30, MCF1R | Race dashes after real ones: a prototype's boxed display, a touring car's white LCD, an endurance car's amber LCD, a late-80s analog cluster, a steering-wheel LCD with shift lights | Always |

Colors and the stock-style dial themes (M Style to Vector) draw their own fuel and oil gauges in the theme's
style, filled to the level, the oil in °F or °C. Group C comes in six colors: Amber, Green, Red, Teal, Blue and White.

Some themes have a Drive page of their own:

| Theme | Its Drive page |
| --- | --- |
| **GT3** | A lap timer. Tap the LAP column as you cross the line each lap to see your lap times and how far ahead or behind your best you are. From a standstill it also times 0-60 mph (0-100 km/h), the quarter mile and 60-0 braking. |
| **Vinyl** | The song playing on your phone: artwork, synced lyrics or a visualizer, and the song's progress |
| **RPG** | A minimap of a made-up world (not GPS) that your car moves across as you drive |
| **Blueprint** | The g-forces as a free body diagram, your records as a parts list, and oil, water and fuel in section |
| **Synthwave** | Your records as arcade high scores (tap the session to restart it), the road rolling by at your speed, and a neon g-force ring |
| **Agent** | Your records as a mission log, the g-forces on a threat radar, and the car's systems with a status line |
| **Prototype, Touring, MCF1, MCF1R** | Your records (tap the session to restart it), the theme's own instrument and the G-meter |
| **LCI** | Your drive in diagonal panels, as that car's own home screen arranges them: Drive (the gear huge, the speed, the drive mode), Revs (the rpm and a slanted red bar, SHIFT at your shift point), Engine (oil, coolant and fuel, each Cold, Ready, Hot or Low) and, in the panel's place, G-force (the g in the cluster's hexagon and your most this session). |
| **LCI 2** | The same as LCI's: your drive in diagonal panels (Drive, Revs, Engine and G-force). Its HUD has yellow shift lights over a slanted rev bar. |
| **LCI 3** | A drift game your driving plays: a coupe from above on a hexagon floor yaws with the cornering g, its tail stepping out, light trails from its rear wheels (blue as it grips, red as it slides). Each slide is scored as it ends, with your best and the session's total in the DRIFT panel. Its HUD is LCI 2's, a little wider and shorter. |
| **E46, E30** | The car's two center air vents, with the panel in the right one. Tap the hazard switch between them to step through your favorites. |

### A theme for each driving mode

**Theme**, **Driving modes** gives each driving mode its own theme and color, for example Colors in blue for Comfort
and red for Sport. It's off by default.

1. Turn on **Theme per driving mode**.
2. Tap a mode to give it the theme that's on now. Or just pick a theme while driving in a mode, and it's kept for that
   mode.

Comfort, Eco Pro, Sport, Sport+ and Individual are always listed, plus any other mode once the car reports it. The
theme changes once a mode has been on for 2 seconds, so stepping through the modes doesn't flick through each theme.
A mode with no theme keeps whatever is on.

### Ambient light

The car's ambient light takes your theme's color. It's on for every theme until you turn it off. The settings are on
the **Theme** page, under **Ambient light**:

| Setting | What it does |
| --- | --- |
| **Change with theme** | On or off for the theme that's on now. Kept per theme, and per color where a theme has colors. Where it's off, the car keeps its own color. |
| **Color** | Step with − and +: **Theme color**, a named color (Red, Orange, Amber, Yellow, Green, Cyan, Blue, Violet, Pink, White), or one of BMW's twelve numbered colors |
| **Multi-color** | On by default. With Theme color picked, the dash, the doors, the center console and the footwells share the theme's colors in proportion to how much of each it draws: Apex's blue, green and red each get their own zones, while a theme of one color stays that color everywhere. LCI and LCI 2 light red, blue and white. |

Your car's brightness is kept. If the lights don't answer, G's Dash asks twice more over the next few minutes (the
Color line says so), then offers only BMW's numbered colors until it starts again.

**Using Ambient config or IterioDev's Ambient Light too?** Both can stay installed, but if one is also setting a
color the two apps take turns, and an amber note appears beside **Ambient light**. Tap the note for what to change:

- **Ambient config:** tap **Original colour** on its Colour tab, and on its Driving modes tab for each mode with its own color.
- **IterioDev's Ambient Light:** turn off its color and its drive-mode colors.

### Cluster & HUD

**Options**, **Cluster & HUD** sets what the instrument cluster and the HUD show. It needs the **Cluster renderer**
tool, version 0.5.1 or newer. The cluster themes are built for the cluster's M layout. If your car uses another
layout, it can be coded to M with BimmerCode.

**The cluster's middle:**

| Pick | Shows |
| --- | --- |
| **Auto** | Directions during a route; G's TV or G's Music when they play there; otherwise the logo |
| **Logo** | Your logo, all the time |
| **Music** | G's Music's lyrics or visualizer |
| **Map** | The CarPlay map (needs Maps on cluster) |
| **Stock** | The car's own |

**The HUD:**

| Pick | Shows |
| --- | --- |
| **Auto** | The map during a route; lyrics while a song plays; otherwise your theme |
| **Theme** | Your theme's HUD |
| **Music** | G's Music's lyrics |
| **Map** | The HUD map (needs Maps on cluster) |
| **Stock** | The car's own |

**The BC button** on the end of the turn signal stalk steps through the cluster picks, or the HUD picks with
**BC button steps the HUD** on, skipping any that can't show right now. Press it a few times quickly to jump ahead; the
pick changes once, about a second after your last press.

**Switches:**

| Switch | Default | What it does |
| --- | --- | --- |
| **Theme dials** | On | Your theme's dials on the cluster. Off gives the car's own dials back. |
| **Full cluster** | On | GT3, E46, Jet, Group C, Agent, Synthwave and LCI only. On draws the whole cluster; off leaves the middle for your cluster pick. |
| **Beside the car's HUD** | On | Draws your HUD smaller, next to the car's own speed and speed-limit sign instead of under them |
| **Stay on in other apps** | On | Keeps your theme's dials and HUD while you use another app. Off, the car's own come back a few seconds after you leave G's Dash. |
| **Cluster sensor fix** | Off | For cars with a driver-attention camera over the top middle of the cluster (some M3 and M4 models). Whole-cluster themes draw a little smaller, clear of it. |
| **Cover AUTO H icons** | Off | Every theme leaves two small see-through boxes at the top right for the car's AUTO H and light icons. On, the theme covers them. |
| **BC button steps the HUD** | Off | Off, the BC button steps the cluster picks. On, it steps the HUD picks instead. |

**Good to know:**

- While a whole-cluster theme shows, the middle is the theme's: no map, logo, lyrics or G's TV there.
- With theme dials on, the car's speed-limit sign and cruise-control readout under the speedometer are covered. Turn
  **Theme dials** off to see them.
- The car's warning lights and its messages under the map (a seat belt or door warning, for example) stay visible.
- Nothing is drawn on the cluster or the HUD while the car switches on or off. It comes back a few seconds later.
- If a theme makes the cluster restart, G's Dash goes back to the car's own dials (or HUD) and says so on this page.
  It stays off for that theme, after updates too, until you tap **Restart cluster** on Help. Other themes work as usual.

### Logo

**Options**, **Logo** sets the logo on the home-screen widget, the cluster and Drive's panel. The default is the G mark
in your theme's style.

- **Use** picks **One logo**, **Per drive mode** or **Per theme**. There's a tile for the main logo and for each drive
  mode or this theme. **Now** marks the one that's showing.
- Tap a tile, then use the buttons under the tiles:
  - **Upload:** scan the code with your phone and pick a GIF or a picture. A photo is sent as a still.
  - **Show default** / **Show mine:** for the main logo.
  - **Remove**
  - **Examples:** Stage 1 to 3, for Comfort, Sport and Sport+.
- A tile without its own logo uses the main one.
- Your uploads share 10 MB. The preview's last line shows how much they use. A GIF over 1.5 MB keeps fewer frames at
  the same speed. If one won't fit, remove one you no longer use.

Uploading needs the car online.

### Engine & warm-up, and Units

- **Engine & warm-up:** your redline and shift point, the temperatures Warm-up counts as ready, the fuel tank size,
  the G-meter's scale, and a reset for your session's peaks.
  - **Max speed** and **Max rpm** (both Auto by default, side by side under Gauges & session) set the scales' tops.
    Step to the values you want (they show **Not applied**), then tap **Apply** and confirm: the cluster redraws its
    dials once for both, showing the car's own for a few seconds. **Undo** or leaving the page keeps the old ones.
    - **Max speed** is in the unit you picked: 100 to 300 mph, or 160 to 400 km/h; mph and km/h each keep their own.
      It changes the center screen and, in the cluster, the speedometer of the OEM-style dials (Colors, M Style, GT,
      Digital '84, Sim Racing, Lumen, Pixel and Vector): their numbers are redrawn for the new top on the same tick
      marks, and the needle follows. Other themes' clusters keep their own scales.
    - **Max rpm** sets the top of the tach, from 6,000 to 10,000 rpm, never below your redline (a 6,500 rpm redline
      makes 6,000 a 7,000 top). It changes the center screen, the HUD and, in the cluster, the tach of the OEM-style
      dials: their ticks and numbers are redrawn for the new top in the theme's own style, and the needle, the red
      from your redline and the shift flash follow. Other themes' clusters keep their own scales.
- **Units:** mph or km/h, °F or °C, and psi, bar or kPa.
  - **Show gear in Drive** shows D3 instead of D when the car reports the gear.
  - **Time zone:** **Car** uses the car's own time zone. If the clocks show the wrong time, pick **Set** and step to
    your UTC offset with − and +.

### Help

| Item | What it does |
| --- | --- |
| **QR code** | Opens this guide on your phone |
| **Cluster report** | Turns the QR code into a report of what the cluster did. Scan each code (tap for the next) and send the text with your question. It holds no VIN or address. |
| **Restart cluster** | For a cluster or HUD that is stuck, blank or dark. With G's Helper installed it restarts the Cluster renderer and clears its guard, then remakes the logo, dials and HUD. Without it, it remakes G's Dash's logo, dials and HUD only. |
| **Reset display guard** | Turns the cluster's dials or the HUD back on after the Cluster renderer switched them off (a dark cluster that a restart does not fix). Needs G's Helper. |
| **Restart renderer** | Restarts the Cluster renderer. Needs G's Helper. |
| **Restart head unit** | Restarts the head unit. Needs G's Helper. |
| **Reset options** | Puts every G's Dash option back to its default. Your logos stay. |
| **Remote logs** | For support. It says *Not set up* on most cars, and that's fine. |

Each fix asks before it does anything. Your settings, favorites and last theme are kept through updates. With
G's Helper installed they also come back if you remove G's Dash and install it again. If Help says *Settings not
backed up*, install G's Helper.

---

## G's Music

G's Music shows what the car is playing from your phone over CarPlay, Android Auto, Bluetooth or USB: large album art,
synced lyrics or a visualizer, and the song's progress. There's nothing to sign in to.

- Control the music from your phone, the steering wheel or the car's media screen.
- Where the car allows it, drag the progress bar to move within the song.
- Album art and lyrics need the car online. Without them, G's Music shows the visualizer, and its settings page says
  the car is offline.

Tap the **G** for settings. Each setting shows all its choices side by side: tap the one you want.

| Section | Setting | Choices |
| --- | --- | --- |
| This screen | **Show** | Lyrics (songs without synced lyrics show the visualizer), Visualizer, or Nothing |
| Visualizer | **Style** | Bars, Spectrum, Wave or Dots |
| Visualizer | **Colors** | Artwork (the album art's colors), White, or Theme (the colors of the theme picked in G's Dash) |
| Visualizer | **Motion** | Calm, Normal or Lively |
| Cluster & HUD | **Cluster** | Off, Lyrics (the visualizer when a song has none) or Visualizer |
| Cluster & HUD | **HUD** | Off or Lyrics |
| Cluster & HUD | **Size** | Small, Medium or Large |

The **Preview** box shows the visualizer as you set it. The cluster's visualizer follows the same style, colors and
motion.

Lyrics in the cluster and the HUD need the Cluster renderer. In the cluster they show when G's Dash's cluster pick is
**Auto** or **Music**.

---

## G's TV

Experimental. The picture shows on the center screen only while the car is in Park.

- **Spelunkr:** channels of programs. **Guide** lists what's on.
- **Your sources:** a direct MP4 (H.264) link. Tap **Add source** and scan the code with your phone to send one. Hold a
  source to rename, change or remove it.
- **Cluster** and **HUD** put the picture there too, while parked.
- **Settings** (tap the **G**): each setting shows all its choices; tap the one you want.
  - **TV:** what happens after driving (resume, or what's on now), the frame rate, and sound (experimental, the car's
    speakers by default).
  - **Cluster & HUD:** whether the TV picture also shows on the cluster or the HUD, and where a phone's picture goes.

### Phone mirroring

Needs the **G's TV Mirroring** tool. Open G's TV and tap **Phone**.

To mirror an iPhone:

1. Keep the car on your iPhone's Personal Hotspot.
2. On the iPhone, open Control Center, tap **Screen Mirroring**, then **G's TV**.
3. Type the code the car shows.
4. For sound, choose the car's Bluetooth as the iPhone's audio output.

**Stop** turns the receiver off. **Picture** chooses the center screen, the instrument cluster or the HUD.

---

## Troubleshooting

### Activation and license

| Problem | What to do |
| --- | --- |
| "No internet" on the activation screen | The car is offline. See [Get the car online](#get-the-car-online), then press **Activate**. |
| "Couldn't read this car's VIN" | Turn the car on fully (not just the screen), wait a few seconds, then tap **Retry**. |
| The code is not recognized | Enter all eight characters. After too many tries, wait a few minutes. |
| "This code is already on another car" | A code is for one car. See [Getting help](#getting-help) to have it moved. |
| "This license is not active" | The order was refunded or charged back. |
| "This code does not include the apps" | It's a Garage-only code. A Garage + Apps code works. |
| "Update the app in the Store" | Update all three apps in the Store, then try again. |

### Internet

| Problem | What to do |
| --- | --- |
| "No internet", or Options shows **Offline** | In the Store, open **Settings**, **Wi-Fi** and join a network (your phone's hotspot works). |
| No lyrics or album art in G's Music | The car has to be online. Some songs have no lyrics; G's Music shows the visualizer for those. |

### Cluster and HUD

| Problem | What to do |
| --- | --- |
| The cluster or HUD is stuck, blank or wrong | G's Dash, **Help**, **Restart cluster** |
| Nothing of G's Dash shows in the cluster | Install the **Cluster renderer** from the Store and check **Theme dials** is on (**Cluster & HUD**). |
| G's Dash went back to the car's own dials or HUD | That theme made the cluster restart, so G's Dash keeps it off. Pick another theme, or **Restart cluster** to try it again. |
| The cluster stays dark, even after restarting the head unit | Pick another theme (or turn **Enabled** off in **Options**), then **Help**, **Restart cluster** with G's Helper installed. Updating the Cluster renderer also clears it. |
| The HUD went back to the car's own and stays there | **Help**, **Reset display guard** (needs G's Helper), or update the Cluster renderer. |
| A camera covers the top of the cluster | Turn on **Cluster sensor fix** (**Cluster & HUD**). |
| The speed-limit sign or cruise control is hidden | Theme dials cover it. Turn **Theme dials** off to see it. |
| The cluster dials look out of place | They're built for the cluster's M layout. Code the cluster to M with BimmerCode. |

### G's Dash

| Problem | What to do |
| --- | --- |
| G's Dash isn't full screen (the car's title bar shows above it) | If Help says another copy of G's Dash is on the unit, tap the note and restart the head unit. If it's still there, remove G's Dash in the Store and install it again. |
| Nothing of G's Dash on the cluster, the HUD or the ambient light | Check **Enabled** at the top of **Options** is **On** (amber when it's off). |
| The clock shows the wrong time | **Units**, **Time zone**, **Set**, and pick your UTC offset. |
| The ambient light keeps changing color | Another ambient app is also setting it. Tap the amber note beside **Ambient light** (**Theme**). |
| A logo upload won't fit | Remove a logo you no longer use, or send a smaller GIF. |

### G's TV

| Problem | What to do |
| --- | --- |
| No picture | It plays only in Park. |
| Phone mirroring asks for G's TV Mirroring | Install it from `sl0w-apps/gs-apps`, then open **Phone** again. |
| The phone's picture dropped | The Phone page says why. Pick **G's TV** in Screen Mirroring on the iPhone again. To watch a video, start Screen Mirroring first and play the video in its app, rather than using the app's own AirPlay button. |
| No sound | Sound is experimental. Check that **Settings**, **Sound** is on **Car speakers**, and that the car's volume is up. |

---

## Questions

**Do the apps need internet all the time?** No. Only to activate, and for lyrics, artwork, video and logo uploads.
Once activated, the apps start without internet.

**Does the license expire?** No. When the car is online, the apps check the license now and then in the background.

**I changed cars.** A code is for one car. See [Getting help](#getting-help) to have it moved.

**How do I update?** In the Store, open **Installed** and tap **Update** or **Update all**. Your settings are kept.

**How do I remove the apps?** Remove them in the Store. To put the cluster and HUD back to stock first, set both
picks to **Stock** and turn **Theme dials** off (**Cluster & HUD**).

**Is it safe to use while driving?** G's TV shows video only in Park. Don't let any app distract you while driving.

---

## Getting help

Most problems are covered in [Troubleshooting](#troubleshooting). If yours isn't:

1. On G's Dash's **Help** page, open **Cluster report** if the problem is in the cluster or HUD.
2. Reply to your order email with what happened, your car's model and year, and the report text if you have it.

Moving a code to another car is done the same way: reply to your order email.

G's Apps are unofficial and not affiliated with or endorsed by BMW.
