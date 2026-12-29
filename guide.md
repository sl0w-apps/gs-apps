# G's Apps user guide

G's Apps are four apps for your BMW's iDrive 7 screen:

- **G's Dash**: your driver display, on the center screen, the instrument cluster and the head-up display (HUD)
- **G's Music**: what your phone is playing, full screen, with album art and synced lyrics
- **G's TV**: video while parked (experimental)
- **G's Games**: classic console games while parked, with your phone or a USB pad as the controller

This page is static: it doesn't send or store anything. G's Dash's **Help** page has a QR code back to it.

**Contents**

1. [Getting started](#getting-started)
2. [G's Dash](#gs-dash)
3. [G's Music](#gs-music)
4. [G's TV](#gs-tv)
5. [G's Games](#gs-games)
6. [Troubleshooting](#troubleshooting)
7. [Questions](#questions)
8. [Getting help](#getting-help)

---

## Getting started

### What you need

- A BMW with an iDrive 7 head unit and the **Store** installed. Setting up the Store is a one-time job with a PC; see
  [the Store's instructions](https://github.com/robertnisipeanu/mgu-store#requirements).
- Internet in the car, to activate, and for lyrics, artwork and video. See [Get the car online](#get-the-car-online).
- Your order code (it looks like `ABCD-2345`).

Three tools install with the apps, from the same source:

| Tool | What it adds | Installed with |
| --- | --- | --- |
| **G's Helper** | One-tap fixes on G's Dash's Help page, and your settings kept through a reinstall | G's Dash, G's Music and G's TV |
| **G's TV Tools** | Your iPhone's screen in G's TV, Send, YouTube, and HEVC and 4K video | G's TV |
| **G's Games Emulator** | Runs the games | G's Games |

Optional tools from the Store add more:

| Tool | What it adds | Where to find it in the Store |
| --- | --- | --- |
| **Cluster renderer** | Anything in the instrument cluster or the HUD: theme dials, logo, lyrics, video | The built-in `robertnisipeanu/idrive-apps` source |
| **Maps on cluster** | The CarPlay map in the cluster and the HUD | The built-in `robertnisipeanu/idrive-apps` source |

### Install

1. In the Store, open **Settings** and add the source `sl0w-apps/gs-apps` (Releases).
2. Install **G's Dash**, **G's Music**, **G's TV** and **G's Games**. The Store installs G's Helper, G's TV Tools and
   G's Games Emulator first, by itself.
3. Install any optional tools you want from the table above. A tool marked *Restart pending* starts working after a
   head-unit restart (Store: **Settings**, **Restart head unit**). G's Helper is one of these the first time.

Updates show up in the Store and never install on their own. Open **Installed** and tap **Update** or **Update all**.

### Get the car online

The apps get their internet from the Store. In the Store, open **Settings**, **Wi-Fi** and join a network. Your phone's
hotspot works. The Store shows **Online** once it's connected. G's Dash's **Options** page also shows **Online** or
**Offline** at the top.

### Activate

1. Get the car online (above).
2. Open any of the apps. The activation screen appears and reads the car's VIN by itself.
3. Type your order code and press **Activate**.

The app starts as soon as it's licensed. One code covers all four apps on one car, so the others start without
asking. If you activated before G's Games came out, it starts with the license you already have: no new code. The license doesn't expire, and after activation the apps work without internet.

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
| **Widgets** | Engine and performance readings as tiles in your theme's style. They open full screen: tap to get **Settings**. Pick **Widgets** on **Cluster & HUD** to show them on the cluster. See [Widgets](#widgets). |
| **Favorites** | Up to 16 favorite themes, shown as their Theme page cards. Tap one to switch to it, tap **+** to add the theme that's on now, and tap **x** to take one off. |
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
ambient light are all the car's own: G's Dash draws nothing there, and G's Music stays off the cluster and the HUD too.
G's TV still shows there when you send its picture there. The dash on the center screen still works. Turn it back on in the same place.

### Themes

Open **Options**, **Theme**:

- Tap a card to switch to that theme at once.
- Star a theme to add it to Favorites (16 at most).
- Where a theme has colors, pick one on the Theme card.

Each theme styles the center screen, the cluster and the HUD together. Cards marked **FULL** draw the whole cluster,
the middle included. The others draw their dials round one rounded window in the middle, which shows the car's map,
the logo, widgets, lyrics or G's TV, each at the same size whatever the theme. The window has a frame in the theme's own
style. Themes with BMW-style dials (M, GT, Sim Racing, Stock, Digital, Lumen, Vector, Pixel and Colors) show it only
for **Map** and **Stock**; without it, the theme's background runs through the middle. The other themes show it for
every pick. **Map size** (in **Advanced**) can make the map larger on the BMW-style themes. **Map** shows the whole map in the window once the phone reconnects after updating; until then the map is
cut to fit. **Stock** shows the car's own map through the window. The car's own readouts around its map stay hidden. The themes that switch
between the two (**Split** or **Full**, at the top of **Cluster & HUD**) draw their dials round a rounded window the same way on **Split**.

| Theme | Style | Whole cluster |
| --- | --- | --- |
| Colors | The car's own stock dials in one of nine colors | No |
| M Style, GT, Digital '84, Sim Racing, Lumen, Pixel, Vector | Sports, race, retro digital, sim racing, glow, pixel art, vector lines | No |
| Desktop '98, Pocket, Heist, Arcade, Pod '04, iDrive CCC | A 90s desktop, a pocket console, a getaway, a coin-op racer, a music player, the first iDrive | No |
| Tuner, Vinyl | 90s tuner dials; the music first (artwork, lyrics, a turntable speedometer) | No |
| Mech | A metal machine, round the map: on the cluster, gunmetal armor plates with black screens, your speed and gear huge inside them, segmented speed and rev bars (yellow to red), fuel and oil as chevrons and hazard stripes. On the center screen its steel shoulders hold your speed and gear, a light bar glows with your revs and flashes at your shift point, and its chest holds the G-meter as a radar scope that locks on as the g builds | No |
| Inferno | Fire round the map: two rings of molten rock, each wearing a crown of flames. The flames catch round the left ring with your speed and round the right with your revs, taller toward the redline, white-hot at the head of the fire and flashing at your shift point, with fuel and oil as beds of coals. The center screen is its own scene: a fire along the bottom that starts as a small flame in the middle and spreads to both edges the faster you go, your speed and gear over it, and the G-meter as a fireball that streams away from the way the car is pushed. In red, blue, green, purple or gold | No |
| Comic | A comic book page round the map: your speed huge in a yellow panel, the gear in a speech bubble, and the revs as a sound effect, VRRROOOOM!, that lights letter by letter and turns white at the redline, with a SHIFT! burst at your shift point and fuel and oil as rows of printed dots. On the center screen your speed sits in a burst with speed lines that reach in farther the faster you go, a narration box tells the story, and the G-meter is a punch that lands where the car is pushed, with its own sound effects | No |
| Christmas | A snowy Christmas night round the map: a pine wreath whose string of lights fills with your speed, a red bow; a candy cane for your revs round your gear in a red ornament, a gold star at your shift point; fuel and oil ribbons, snowflakes | No |
| Fruitiger | The glossy sky-and-water look of the late 2000s round the map: your speed in a glass orb ringed by bubbles that fill with it; your revs as a gel arc round your gear in a green orb, a sun glint at your shift point; fuel and oil as glass tubes of water; a blue sky, clouds, soap bubbles and a green hill | No |
| Streak | A night drive in one long exposure, stripped to one idea: a single streak of light. It starts hair-thin, runs the width of the cluster over a wet road and whips up the right side with your revs, red past the redline and all red at your shift point, with your speed and gear large above it. Fuel and oil are two fine lines in the corner (amber when low or hot). On the center screen a night road in one long exposure: headlights and tail lights run to the horizon as ribbons, faster as you go, your own streak reaches down the road with your revs, and the road itself is the G-meter: it bends the way you corner, and its horizon moves as you brake and pull. The HUD has the same streak. | Yes |
| Neon | Neon signs on a brick wall at night, round the map. Your speed is bent from one big glass tube with the drive mode in script over it, and your revs climb a lightning bolt of nested tubes, red from the redline, the whole bolt flashing electric blue at your shift point. Fuel and oil are tubes of gas lit as far as they are full, red when low or hot, and everything lights the bricks behind it. On the center screen a rocket's neon flames grow with your revs, stars chase past it at your speed, and the G-meter is an atomic starburst whose rays light toward the g. | No |
| LCI 2 | A late M car's race display round the map: the speedometer's blue chevron and the tach's red one by the cluster's edges, the speed and gear inside them | No |
| GT3, E46, Jet, Group C, Agent, Synthwave, LCI 4 | A GT3 race dash, the E46's orange dials, a fighter jet, an 80s endurance racer, a spy car's gadget dashboard, an 80s neon night drive, a late M car's curved display (on the whole cluster a faceted blue panel with the speed and the gear, a slanted red rev bar, shift lights over the top and slanted oil, coolant and fuel gauges; round the map, the G-meter in a blue hexagon and a slanted rev band) | Yes, switchable |
| Apex, Dials, RPG, Blueprint | A modern sport cluster, five classic gauges, a role-playing game's menu, an engineering drawing | Always |
| LCI | A late M car's curved display: the G-meter in a blue hexagon, the gear huge in a blue panel, the revs as a slanted red band; round the map, the same split cluster as LCI 4 | Yes, switchable |
| LCI 3 | The M View hex across the whole cluster: a navy plate, the gear with its program beside it, a blue speed line and a red rev band | Always |
| F90 | A late-2010s M sedan's digital cluster: two big round dials on black, white rims and italic figures, silver-edged red needles on chrome hubs, the tach's band yellow just before your redline and red past it; between them the drive mode under the engine, suspension and steering icons and the gear with three shift bars, red and silver lines below, the speed and oil temperature in figures inside the dials, the fuel and coolant on short arcs outside them | Always |
| Track | An M car's own M view: two crescent rev bands either side of the gear and speed, lit silver with a red tip at your revs and flashing white past your shift point; shift arrows by the gear; a G diagram on the left (the g as a red dot round a car seen from above), a list in the car's drive-settings style on the right (the drive mode and its level, coolant, shift coming up); fuel and oil temperature on arcs in the corners | Always |
| Prototype, Touring, MCF1, E30, ZGT | Race dashes after real ones: a prototype's boxed display, a touring car's white LCD, an endurance car's amber LCD, a late-80s analog cluster, a steering-wheel LCD with shift lights | Always |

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
| **Prototype, Touring, MCF1, ZGT** | Your records (tap the session to restart it), the theme's own instrument and the G-meter |
| **LCI**, **LCI 4** | Your drive in diagonal panels, as that car's own home screen arranges them: Drive (the gear huge, the speed, the drive mode), Revs (the rpm and a slanted red bar, SHIFT at your shift point), Engine (oil, coolant and fuel, each Cold, Ready, Hot or Low) and, in the panel's place, G-force (the g in the cluster's hexagon and your most this session). |
| **LCI 2** | The same as LCI's: your drive in diagonal panels (Drive, Revs, Engine and G-force). Its HUD has yellow shift lights over a slanted rev bar. |
| **LCI 3** | A drift game your driving plays: a coupe from above on a hexagon floor yaws with the cornering g, its tail stepping out, light trails from its rear wheels (blue as it grips, red as it slides). Each slide is scored as it ends, with your best and the session's total in the DRIFT panel. Its HUD is LCI 2's, a little wider and shorter. |
| **F90** | Your drive in four upright tiles, in the style of that car's own head unit: Drive (the gear huge, the speed, the drive mode), Revs (the rpm and a bar, red past the redline, SHIFT at your shift point), Engine (oil and coolant, READY, COLD or HOT, and the fuel) and G-force (music or the logo there instead when picked). Its HUD is a round tach with the red needle. |
| **Track** | Your session for a track day: its time (tap it to start again) and its records (top speed, the most lateral, braking and accelerating g, the highest revs), a trace of the last 30 seconds (the speed in white, the revs in red) and a friction circle with the g's trail. Its HUD has shift lights over a rev bar. |
| **Christmas** | A snowy night: snow falling all the time (drifting sideways faster as you speed up) over a decorated tree that shakes every time you shift up or down, snow falling from its branches and its star flaring; your speed, your gear in an ornament and a string of lights for your revs; on the right, a stack of presents that leans as you turn and tips toward you as you brake, the g on a gift tag |
| **Fruitiger** | A blue sky with clouds drifting and bubbles rising from a green hill; your speed in a glass orb, your revs as a gel arc round your gear; on the right, a glass orb half full of water whose surface tilts as you turn (sloshing and settling) and ripples as you brake or speed up, the g on a glossy pill |
| **E46, E30** | The car's two center air vents, with the panel in the right one. Tap the hazard switch between them to step through your favorites. |

### A theme for each driving mode

**Theme**, **Driving modes** gives each driving mode its own theme and color, for example Colors in blue for Comfort
and red for Sport. It's off by default.

1. Turn on **Theme per driving mode**.
2. Tap a mode to give it the theme that's on now. Tap its **x** to clear it.

A mode's theme only changes when you tap it here. Picking another theme while you drive doesn't change what the mode
is set to: the theme you picked stays until the car changes mode, and the mode's own theme comes back the next time
the car is in it.

Comfort, Eco Pro, Sport, Sport+ and Individual are always listed, plus any other mode once the car reports it. The
theme changes once a mode has been on for a moment, so stepping through the modes doesn't flick through each theme.
A mode with no theme keeps whatever is on.

### Changing themes on the cluster

The old theme stays on the cluster until the new one is ready, then slides away as the new one takes its place. For
faster changes, set **Theme change** to **Instant** under **Advanced**: the new theme replaces the old one as soon as it's ready, with no slide. The themes you used last stay loaded on the cluster
while there is room, so going back to one is quick. Into a split theme, the change
waits for the middle (your logo) to be ready, so it may come a moment after the pick. With a split theme, the map in
the middle stays while the dials change. Leaving a full-cluster theme, the middle stays dark until the new theme is
up, never the car's own. A theme you pick goes up straight away; tapping through several in a row puts up the last one you stop on.

A theme the cluster hasn't shown lately can take a few seconds the first time. While it loads, the card you tapped on
the **Theme** page shows **Loading cluster** with a spinner, then **On the cluster** with a check once it's up.
Switching with the gear on Drive or the BC button, the toast says the same. A quick switch shows nothing.

### Drive mode pop-up

When you change the drive mode, the center screen dims and shows the new mode's name full screen for a couple of
seconds in the mode's color (Sport in orange, Comfort in blue, Eco Pro in green), as the car's own pop-up does. With
**Theme per driving mode** on, it also names the theme that mode brings. Tap the screen to close it early. It shows
over any page of G's Dash while G's Dash is on screen.

Turn it off with **Drive mode pop-up** (**Cluster & HUD**, then **Advanced**). It's on by default.

### Ambient light

The car's ambient light takes your theme's color. It's on for every theme until you turn it off. The settings are on
the **Theme** page, under **Ambient light**:

| Setting | What it does |
| --- | --- |
| **Change with theme** | On or off for the theme that's on now. Kept per theme, and per color where a theme has colors. Where it's off, the car keeps its own color. |
| **Color** | Step with − and +: **Theme color**, a named color (Red, Orange, Amber, Yellow, Green, Cyan, Blue, Violet, Pink, White), or one of BMW's twelve numbered colors |
| **Multi-color** | On by default. With Theme color picked, a theme that has colors to choose from (Colors, Digital '84, Pixel, Pocket and others) lights the whole cabin in the color you picked; Vector's Motorsport lights the M colors. In the other themes the dash, the doors, the center console and the footwells share the theme's own colors, two-tone wherever the theme draws two: F90's white dash over red, Blueprint's white over blue, Prototype's blue over yellow, Synthwave's cyan and pink, M Style's blue and red, LCI's red, blue and white, Apex's blue, green and red. A theme of one color stays that color everywhere. |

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
| **Auto** | Directions during a route; G's TV or G's Music when they play there; otherwise the logo, also while you use another app for as long as your theme stays on the cluster |
| **Logo** | Your logo |
| **Music** | G's Music's lyrics or visualizer; "Nothing playing" when no song is on |
| **Widgets** | Your widgets from the **Widgets** page |
| **Map** | The CarPlay map (needs Maps on cluster). Until the map arrives, the cluster says "Loading Maps on cluster", adding "Try navigating on your phone" if it takes more than about 5 seconds. If Maps on cluster has been turned off in its own app, it says "Maps on cluster is disabled" instead |
| **Stock** | The car's own |

**The HUD:**

| Pick | Shows |
| --- | --- |
| **Auto** | The map during a route (your theme instead while **Map size** Wide or Full has the map on the cluster); lyrics while a song plays; otherwise your theme |
| **Theme** | Your theme's HUD |
| **Music** | G's Music's lyrics, or the song's title and artist when it has no synced lyrics; "Nothing playing" when no song is on |
| **Widgets** | Your widgets from the **Widgets** page, in your theme's style |
| **Map** | The HUD map (needs Maps on cluster) |
| **Stock** | The car's own |

Whatever the picks, G's TV's picture takes the cluster's middle or the HUD while you send it there, and the pick comes
back when it stops. Changing the pick here while it shows takes G's TV off. Directions during a route still take the cluster's middle, and so does a whole-cluster
theme.

Each pick has its own icon; **Stock**, the car's own, has none. A pick that needs something first says what under its
name: a tool to install, G's Music to open once, or **Maps on cluster** turned on in its own app.

**Cluster** (the switch at the top, on by default) puts your theme's dials on the cluster. Off gives the car's own
dials back.

**Split** or **Full** (beside it, **Full** by default) shows only with E46, Jet, Group C, Agent, Synthwave, LCI and
LCI 4. **Full** draws the whole cluster; **Split** draws the dials round a rounded window for your cluster pick.
GT3 always draws the whole cluster.

**BC button** (at the bottom) chooses what the BC button on the end of the turn signal stalk steps through: **Cycle
cluster** (the cluster picks), **Cycle HUD** (the HUD picks), **Cycle favorite themes** (the themes you starred on the
**Theme** page; it needs two or more) or **Cycle widget layouts** (the layouts you saved on the Widget settings page; it
needs two or more, and the first press shows the widgets on the cluster if they aren't there yet). It skips any pick
that can't show right now. Press it a few times quickly to jump ahead; the change comes once, about a second after your
last press.

**Advanced** (the button at the bottom right of **Cluster & HUD**):

| Setting | Default | What it does |
| --- | --- | --- |
| **Map size** | Default | How big the map is on the cluster while it shows there (the Map pick, or Auto during a route). **Default**: in the theme's window between the speed and the gear, the same window the logo, widgets and G's Music always use, whatever size the map has (G's TV and G's Games go by **Content size**). The larger sizes are for M Style and the other BMW-style themes. **Medium** reaches just past the speed and the gear. **Wide** shows all of the map at its own shape across the middle of the dials, its sides fading into them. **Full** fills the space inside the dials, behind their numbers and down to the foot of the dials; the phone draws it a little smaller and the cluster stretches it, so the dials stay smooth. Wide and Full always cover the car's AUTO H and PARK icons. Wide and Full send a much larger map to the cluster: with a lot moving, the map and the dials can lag, so G's Dash asks before turning either on, and while one shows the HUD's **Auto** keeps your theme instead of a second map. Each size has its own map layout: when the phone sends its whole cluster picture (Maps on cluster 0.18.0 or later, with map layouts), all of the map shows at that size, nothing cut or stretched, from the next time the phone connects. When it sends only the 1088x480 map, as CarPlay does on most cars, Wide still shows all of it; Default and Medium show its full height with the sides cut, and Full its full width with the top and bottom cut. With Wide or Full in Auto, the theme switches to its larger version when a route starts and back when it ends. Other themes show the larger sizes dimmed. |
| **Content size** | Default | How big G's TV and G's Games are on the cluster. **Default**: the picture fits in the theme's window, the speed and gear beside it as always. **Wide**: a larger window, just past the speed and gear, the same as **Map size** Medium (M Style and the other BMW-style themes only; the others keep their window). A picture keeps its own shape, so a tall video grows less than a wide one. The logo, widgets, G's Music and Stock never change with it. |
| **Theme change** | Slide | How a new theme replaces the old one on the cluster: **Slide**, or **Instant** for a faster change. |
| **Model badge** | On | The car's model badge (M440i, for example) at the top middle of the cluster, above the map, in a plaque in the theme's style, at every Map size. Off, the theme covers the badge and the plaque goes too. Whole-cluster themes always cover it. |
| **Small HUD** | On | Draws your HUD smaller, next to the car's own speed and speed-limit sign instead of under them. |
| **Drive mode pop-up** | On | A change of drive mode shows the new mode's name full screen on the center screen. |
| **Speed limit sign** | Off | Opens a small window in the theme under the speedometer, so the car's own speed-limit sign shows through. While the car shows no sign, a piece of its own speedometer shows in that window. |
| **Stay on in other apps** | On | Keeps your theme's dials and HUD while you use another app. Off, the car's own come back a few seconds after you leave G's Dash. |
| **Cluster sensor fix** | Off | For cars with a driver-attention camera over the top middle of the cluster (some M3 and M4 models). One setting for every theme, always shown: whole-cluster themes draw a little smaller, clear of it. The themes with a map window already keep clear of the camera. |
| **Cover AUTO H icons** | Off | Every theme leaves two small see-through boxes at the top right for the car's AUTO H and light icons. On, the theme covers them. With **Map size** Wide or Full they're always covered (the switch shows that, dimmed). |

The page scrolls when its rows don't all fit. A switch a theme can't use is shown dimmed, with the reason, never hidden.
**Maps on cluster** has no switch here: it's on as the tool installs it, and its own app turns it on or off.

**Turn card.** Maps on cluster's turn card (the next turn's arrow, distance and road) shows on the map inside a G's Dash theme too, at the top or bottom of the map as its own app sets it. This needs Cluster renderer 0.11.0 and Maps on cluster 0.20.0 or newer; with older ones the map shows without the card.

**Good to know:**

- Themes with a map window leave the car's own model badge (M440i, for example) showing at the top middle of the cluster, as the car draws it, in a plaque in the theme's style, while **Model badge** is on. Whole-cluster themes cover it.
- While a whole-cluster theme shows, the middle is the theme's: no map, logo, lyrics or G's TV there. G's TV's
  picture still shows on the HUD.
- With **Cluster** on, the car's speed-limit sign and cruise-control readout under the speedometer are covered.
  **Speed limit sign** (in **Advanced**) lets the sign show through; turn **Cluster** off to see both.
- The car's warning lights stay visible. Its messages at the bottom middle (a seat belt or door warning, for example)
  show through every theme: a whole-cluster theme opens a window for a message while it is up and closes it after.
- When the middle of the cluster changes (to the map, the logo or G's Music), it goes dark for a moment while the new
  picture loads, instead of showing the car's own map. If the new picture never comes (no map from the phone, say),
  the car's own shows after 5 seconds.
- Nothing is drawn on the cluster or the HUD while the car switches on or off. It comes back a few seconds later.
- If a theme makes the cluster restart, G's Dash goes back to the car's own dials (or HUD) and says so on this page.
  It stays off for that theme, after updates too, until you tap **Restart cluster** on Help. If it happens a second time, it stays off until an update changes how that theme is drawn. Other themes work as usual.

### Widgets

The **Widgets** page, left of **Favorites**, shows the readings tuners watch most as tiles drawn in your theme's style.
Each tile has its icon and name at the top, the value in your units in the middle, and a bar with an orange mark where
the reading needs care.
The bar turns orange past it.

- The page opens full screen: the tiles across the whole center screen, as large as they go. Tap anywhere for the page
  with its **Full screen** and **Settings** buttons. It opens full screen again each time you come back to it.
- To show the same tiles in the cluster's middle, pick **Widgets** on **Cluster & HUD**. It works like **Logo** there:
  directions during a route don't take it over.
- **Settings** sets how many tiles show (**6**, **4**, **3**, **2** or **1**) and which reading goes where. Tap a place
  in the layout, then a reading. A reading that's already in another place swaps with it. Drag the list of readings, or
  turn the controller, to see the rest of it.
- **Save layout** (under the readings) keeps the count and readings showing now, up to 6 layouts, named **A** to **F**. Tap a saved one to
  show it again, or its **x** to delete it. With **BC button** set to **Cycle widget layouts** (**Cluster & HUD**), the BC
  button steps through them on the cluster.
- **Widgets** is a HUD pick too, on **Cluster & HUD**: the same tiles on the HUD.

| Reading | Where it comes from |
| --- | --- |
| **Oil**, **Coolant** | The engine's temperatures |
| **Gearbox oil** | The gearbox oil temperature, from the car, or asked from the gearbox computer when the car doesn't send it |
| **Outside** | The outside temperature. The bar turns orange near freezing. |
| **Intake air**, **Charge air** | The air going into the engine, and the charged air before the throttle\* |
| **Exhaust** | The exhaust temperature after the catalyst, as the engine computer works it out\* |
| **Tire temp** | The hottest of the four tires |
| **Boost** | The boost, as the car's Sport display shows it |
| **Boost peak** | The highest boost of this drive, counted while the tile is showing: the engine computer's reading where it gives one, else the Sport display's. It starts again when the tile has not been showing, or the engine has been off, for 10 minutes |
| **Boost actual**, **Boost target** | The boost the engine makes and the boost it aims for, above the air outside (below 0 off the throttle)\* |
| **Oil pressure**, **Fuel pressure** | The engine's oil pressure and the fuel pressure on the low side\* |
| **Torque**, **Power** | Engine torque, and power as a share of the engine's maximum |
| **Engine speed**, **Speed**, **G-force** | Revs, road speed, and the combined G-force |
| **Timing** | Ignition timing\* |
| **Lambda** | The air-fuel ratio as lambda (1.00 is ideal; under 1 is rich)\* |
| **Speed limit** | The speed limit the car recognizes, as its sign shows it. Shows **--** while the car reports none (this reading is new: tell us if it never shows on your car) |
| **Misfires** | Misfires on every cylinder together, as the engine computer counts them over the last while, and the cylinder with the most (**CYL 4**)\* |
| **Logo** | Your logo's G mark, to fill a place |

\* G's Dash asks the engine computer for these (read only), only while a widget shows them. They update about once a
second, slower than the car's own readings. A car whose engine computer doesn't have one shows **--**.

A reading the car doesn't send shows **--**.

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
    - **Max speed** is in the unit you picked: Auto, 160 or 200 mph, or Auto, 240 or 320 km/h; mph and km/h each keep
      their own. The OEM-style dials' own scale reaches 200 mph (320 km/h).
      It changes the center screen and, in the cluster, the speedometer of the OEM-style dials (Colors, M Style, GT,
      Digital '84, Sim Racing, Lumen, Pixel and Vector), and the needle follows. Their numbers are redrawn for the new
      top in round steps: 160 mph reads 0, 20, 40 ... 160, with the tick marks moved to match. Other themes' clusters
      keep their own scales.
    - **Max rpm** sets the top of the tach, from 6,000 to 9,000 rpm, never below your redline (a 6,500 rpm redline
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
| **Cluster report** | Turns the QR code into a report of what the cluster did. Scan it and your phone opens the report as one text file: send that with your question. The file is online for 3 hours, and anyone with its link can read it; it holds no VIN or address. Without internet in the car, the code holds a short report as text instead. |
| **Restart cluster** | For a cluster or HUD that is stuck, blank or dark. With G's Helper installed it restarts the Cluster renderer and clears its guard, then remakes the logo, dials and HUD. Without it, it remakes G's Dash's logo, dials and HUD only. |
| **Reset display guard** | Turns the cluster's dials or the HUD back on after the Cluster renderer switched them off (a dark cluster that a restart does not fix). Needs G's Helper. |
| **Restart renderer** | Restarts the Cluster renderer. Needs G's Helper. |
| **Restart head unit** | Restarts the head unit. Needs G's Helper. |
| **Reset options** | Puts every G's Dash option back to its default. Your logos stay. |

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
- Until a song's album art arrives, and when there is none or the car is offline, its title and artist show, large,
  where the art would be: on this screen, on the home-screen widget and on G's Dash's **Music** panel. Never a stand-in
  picture.

Tap the **G** for settings. Each setting shows all its choices side by side: tap the one you want.

| Section | Setting | Choices |
| --- | --- | --- |
| This screen | **Layout** | Artwork and lyrics, or Full-screen visualizer (the visualizer across the whole screen, nothing else) |
| This screen | **Show** | Lyrics (songs without synced lyrics show the visualizer), Visualizer, or Nothing, beside the art |
| This screen | **Song name** | Without artwork (the title and artist only when a song has no art), or Always (also above the lyrics) |
| Visualizer | **Style** | Bars, Spectrum, Wave or Dots |
| Visualizer | **Colors** | Artwork (the album art's colors), White, or Theme (the colors of the theme picked in G's Dash) |
| Visualizer | **Motion** | Calm, Normal or Lively |
| Cluster & HUD | **Cluster** | Off, Lyrics (the visualizer when a song has none) or Visualizer |
| Cluster & HUD | **HUD** | Off or Lyrics |
| Cluster & HUD | **Size** | Small, Medium or Large |

The **Preview** box shows the visualizer as you set it. The cluster's visualizer follows the same style, colors and
motion.

Lyrics in the cluster and the HUD need the Cluster renderer. In the cluster they show when G's Dash's cluster pick is
**Auto** or **Music**. On the HUD, **Music** shows the title and artist for a song without synced lyrics; **Auto**
shows only lyrics and leaves the HUD to your theme otherwise. With **Music** picked, the cluster and the HUD say
"Nothing playing" while no song is on, and a paused song stays up; **Auto** gives the space back instead.

---

## G's TV

Experimental. The picture shows on the center screen only while the car is in Park. With **G's TV Tools**,
H.264 and HEVC play up to 4K, shown at 1080p, including a portrait clip from a phone (4K needs version 0.4.0). Without that tool, or when it
is missing or too old, video is H.264 up to 720p and the car says: Install or update G's TV Tools for 1080p and HEVC.
While a video plays, the status line names the decoder. Hardware, or software in G's TV Tools 0.16.0 or newer when the
car's hardware decoder won't start, shows frames per second and how many were dropped.
The built-in decoder shows how many milliseconds a frame took. A video can still stutter if that number stays high.

**Video in motion** (**Settings**) is a diagnostic option only. Use it at your own risk, and never watch video while
driving. Turning it on asks you to accept a warning first. While it is on, video plays on the center screen, the
cluster and the HUD while the car moves.

G's TV opens on **What to watch**: a card for each thing it plays, **YouTube** and **Spelunkr** first, then **Phone
screen**, **Send a video**, your own sources and **Add source** (swipe sideways for the rest). Each card says what is on it now: the
channel and program to carry on with, the YouTube video you left, or whose YouTube account is signed in. Tap a card to
open it. Starting another card stops the YouTube video and keeps its place; opening **YouTube** again carries on there.

**Leaving the app and stopping it.** G's TV keeps playing when you open another app: on the cluster or the HUD if you
sent it there, otherwise its sound only. After a drive it starts again by itself only where the picture shows. **Stop**,
on every player, ends what is playing, takes it off the cluster and the HUD and closes the browser. **Exit**, at the top
of **What to watch**, does the same and closes G's TV. After either, G's TV uses almost no processor time until you play
something again.

- **Spelunkr:** channels of programs. **Guide** lists what's on.
- **YouTube:** search and watch YouTube. Needs **G's TV Tools** 0.10.3 or newer and the car on your
  phone's hotspot. Tap the search field for the car's own keyboard (the one the Store's Add source uses), or type
  on the keys G's TV shows under it. Your last searches show in the empty field. Tap **Search**, then a video. Each video in the
  lists shows its thumbnail and length, loaded over the hotspot as you scroll. Results come 20 at a time: **More results** under the list adds the next 20. Tap the picture for **Pause**, the 10-second
  skips, **Skip ad**, the time bar (drag its dot, or tap along the bar, to move through the video; it shows the time
  under your finger and moves there when you let go), and **Cluster** or **HUD** to show the picture there too (the center screen always plays it,
  as for TV; the cluster and HUD need the **Cluster renderer** tool). It is YouTube's own website in a browser
  that G's TV Tools runs, so YouTube's ads play. The first time, G's TV Tools downloads that browser (about 130 MB
  over the hotspot). A bar shows how far YouTube has got: the download, starting the browser, then opening, buffering
  and starting the video. With G's TV Tools 0.11.0 or newer, the car's hardware decoder shows the picture, so it plays
  smoothly; the bar stays up for a few seconds at the start until that picture is ready. When the car's hardware
  decoder won't start, G's TV Tools 0.16.0 or newer decodes the picture itself (in software) at up to 720p, and
  steps down to 480p, then 360p (G's TV Tools 0.16.1), if the car can't keep up. Older versions send only a picture or two a second then. The video pauses when the car leaves Park. With G's TV
  Tools 0.12.0 or newer, the sound plays through the car's speakers (experimental): it starts
  a few seconds after the picture, and again after a skip or an ad. While the video waits for data, the sound waits too. **Phone** (next to **Search**) shows two
  ways to pick the video on a phone. Scan the QR code with a phone on the car's Wi-Fi to open a page where you paste
  a YouTube link (in the YouTube app: Share, then Copy link) or type a search, and can pause or skip what is playing;
  the code changes each time YouTube is opened, and opening YouTube stops **Send**. Or cast from the YouTube app
  (G's TV Tools 0.13.0 or newer): tap the app's Cast icon and choose **G's TV** when
  the phone is on the same Wi-Fi as the car, or link it with the TV code shown (in the app: your picture, Settings,
  General, Watch on TV, Enter TV code). The video plays on the car while the YouTube page is open; play, pause and
  skip work from the phone and from the car. **Sign in** (next to **Phone**, G's TV Tools 0.17.0 or newer) shows a QR
  code at once: scan it with a phone on the car's Wi-Fi and do Google's own sign-in on the page it opens (it shows the
  car's browser; type in the box at the top and tap the picture). The page on the car says how far it has got. The
  first time, G's TV Tools downloads a second browser for this (about 210 MB). Once signed in, your subscriptions open,
  and **Liked**, **Playlists** (Watch later first) and **Subscriptions** list your own videos with their thumbnails
  (a playlist's cover with G's TV Tools 0.18.0 or newer), in the empty search field and under **Account**, which also
  has **Sign out**. The car keeps only YouTube's sign-in cookies, never the password; **Sign out** signs the car's
  browser out and forgets them. Google may still ask for an extra check or refuse the browser. Videos still play with
  YouTube's ads, as when signed out.
- **Your sources:** a direct H.264 MP4, or an HLS link (a `.m3u8` of H.264 video and AAC sound). Tap **Add source** and
  scan the code with your phone to send one. Hold a source to rename, change or remove it.
- **Send:** a video from the phone's camera roll. The car shows a QR code. On the phone, choose the video and keep that
  page open. Play, pause, the 10-second skips and the bar on the phone control the picture. The car does not keep a copy. On an iPhone the
  picker often converts the video to H.264. HEVC plays when G's TV Tools 0.3.0 is installed. The page says whether
  its port is listening and whether this car can open it.
- **Size** makes the picture larger on the center screen, on a TV channel and YouTube. The screen is
  much wider than a video, so a whole picture (**Fit**) has black bars beside it. **Full** grows it until it reaches
  from side to side, which cuts its top and bottom (more than a third of a normal 16:9 video, so titles and subtitles
  at the edges can be lost); **Zoom** is halfway. Each tap goes to the next, and the choice is kept. The picture is
  never stretched out of shape. The cluster and the HUD keep their own size.
- **Cluster** and **HUD** put the picture there too: a TV channel, YouTube, a video sent from your
  phone or your phone's screen. The center screen always plays it; one of the two at a time. G's TV goes there only
  when you choose it, and starts with both off each time the car does. If G's Dash has **Map** or **Stock** there, it
  makes room as if you had picked **Auto**, and your pick comes back when G's TV leaves. Change that pick in G's Dash
  yourself and G's TV turns **Cluster** or **HUD** off; choose it here again to bring the picture back. During a route
  the cluster shows the directions, and TV returns when the route ends. A whole-cluster theme without a window has no
  room for it (the HUD still works), and G's TV says so.
  In the cluster the picture is sized to the part of the middle you can see (your G's Dash theme's window, or the
  car's own map between its dials), so none of it is hidden under the dials or their fade.
- **Settings** (tap the **G**): **Video in motion** (see above), and **YouTube storage**: the two browsers G's TV Tools
  keeps for YouTube (the video browser, and the sign-in browser once you have signed in), with their size. **Delete**
  (tap it twice) frees that space; the browser downloads again the next time a video plays or you sign in, and your
  sign-in stays. They are in G's TV Tools' own folder, not in G's TV's space. Cluster and HUD are chosen on the player. After driving, what was playing carries on where you stopped.

### Phone mirroring

Needs the **G's TV Tools** tool. Open G's TV and tap **Phone screen**.

To mirror an iPhone:

1. Keep the car on your iPhone's Personal Hotspot.
2. On the iPhone, open Control Center, tap **Screen Mirroring**, then **G's TV**.
3. Type the code the car shows.
4. For sound, choose the car's Bluetooth as the iPhone's audio output.

**Stop** turns the receiver off. The picture plays on the center screen; **Cluster** or **HUD** shows it there too.

## G's Games

Classic console games on the center screen, only while the car is in Park: NES, SNES, Game Boy, Game Boy Color, GBA,
Genesis, PlayStation and Nintendo 64. You supply the games: none are included, and G's Games doesn't download any.

**Video in motion** (the pause menu, under **Full screen**) is a diagnostic option only. Use it at your own risk, and
never watch video while driving. Turning it on asks you to accept a warning first. While it is on, games keep playing
on the center screen, the cluster and the HUD while the car moves.

- **Library:** a tile for each console, with your games on it, and a **Continue** card for the last game you played.
  Tap a console to see its games, then a cover to play. **Get artwork** finds covers when the car is online. **Edit**
  lets you find a game's artwork again, clear it, or delete the game.
- **Add games:** scan the code with your phone and send a game you own: the game file or a `.zip` of it. A
  PlayStation game can be a `.cue` with its `.bin` tracks, a `.chd`, a `.pbp` or an `.iso`. Games, saves and artwork
  are kept by G's Games Emulator, outside the space the car gives the app itself: up to 4 GB, or 1 to 32 GB as you
  choose in **Settings** (**Game storage**), never more than the head unit has free. **Add games** shows how much is
  used. **Delete all games** (tap it, then **Sure?**) deletes every game, save, artwork and BIOS file. The games stay
  on the head unit when you uninstall G's Games, so delete them first if you are removing it for good. **New link**
  gives a new code and stops the old one.
- **PlayStation needs its BIOS,** a 512 KB file from a PlayStation you own. Open **PlayStation** in the library and
  scan its code to send it.
- **Players:** up to four. Each phone that scans the code on **Players** becomes the next player and shows a
  controller; a USB pad plugged into the car's USB port does too. Tap one player, then another, to swap them.
  **Buttons** sets which button does what for that pad and each console, and the stick's directions.
- **Playing:** the game shows in the middle with nothing over it. **Full screen** shows just the game; tap it, or
  press the controller's back button, to get the buttons back.
- **Menu** (beside the game, or in the top bar on any page while a game is loaded) pauses the game and opens the
  menu: **Resume**, **Restart** and **Quit**, three save slots, **Where you left off**, and
  the options: **Sound**, **Also on** (a copy of the game in the cluster or on the HUD, with the Cluster renderer),
  and **Full screen** (**Fit** keeps the game's shape, **Stretch** fills the screen). The back button resumes. If
  something is wrong, the **Status** lines at the bottom of the menu say what.
- **When the car moves,** the game saves where you are and stops. Park again and it picks up right there.

Nintendo 64 and PlayStation are the most demanding: some games may run slowly.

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
| "Update the app in the Store" | Update all the apps in the Store, then try again. |

### Internet

| Problem | What to do |
| --- | --- |
| "No internet", or Options shows **Offline** | In the Store, open **Settings**, **Wi-Fi** and join a network (your phone's hotspot works). |
| No lyrics or album art in G's Music | The car has to be online. Some songs have no lyrics; G's Music shows the visualizer for those. |

### Cluster and HUD

| Problem | What to do |
| --- | --- |
| The cluster or HUD is stuck, blank or wrong | G's Dash, **Help**, **Restart cluster** |
| Nothing of G's Dash shows in the cluster | Install the **Cluster renderer** from the Store and check **Cluster** is on (**Cluster & HUD**). |
| G's Dash went back to the car's own dials or HUD | That theme made the cluster restart, so G's Dash keeps it off. Pick another theme, or **Restart cluster** to try it again (once: after a second time it waits for an update). |
| The cluster stays dark, even after restarting the head unit | Pick another theme (or turn **Enabled** off in **Options**), then **Help**, **Restart cluster** with G's Helper installed. Updating the Cluster renderer also clears it. |
| No cluster or HUD, and **Options** says "the cluster restarted twice" | The Cluster renderer keeps G's Dash off after two cluster restarts in a few minutes. Switch the car off and let it sleep for 2 minutes, or **Help**, **Restart cluster** with G's Helper installed. |
| The HUD went back to the car's own and stays there | **Help**, **Reset display guard** (needs G's Helper), or update the Cluster renderer. |
| A camera covers the top of the cluster | With a whole-cluster theme, turn on **Cluster sensor fix** (**Cluster & HUD**, then **Advanced**). The themes with a map window keep clear of the camera on their own. |
| The speed-limit sign or cruise control is hidden | Your theme's dials cover it. Turn **Cluster** off to see it. |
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
| "Install or update G's TV Tools for 1080p and HEVC" | The video is HEVC or larger than 720p, and the mirroring tool is missing, older than 0.3.0, or its hardware decoder did not start. The words in parentheses say which. H.264 up to 720p still plays. |
| "4K needs G's TV Tools 0.4.0 or newer" | The decoder on the car is older. Update G's TV Tools from the Store. If it is up to date, a second, older copy may be installed (from another Store source): remove the older one. |
| "4K needs G's TV Tools' hardware decoder" | The decoder did not answer. The words in parentheses say why. Restart the car once; if it stays, reinstall G's TV Tools. |
| "plays up to 4K" | The video is larger than 4K. Use a smaller copy. |
| "plays up to 720p" | The built-in decoder's limit, when the mirroring tool is not in use. |
| "sound is not AAC" | The picture can still play. The car's speakers need AAC. |
| YouTube: "needs G's TV Tools 0.10.3 or later" | Update G's TV Tools in the Store. |
| YouTube: "Waiting for G's TV Tools' YouTube service" | The service is not answering. Update G's TV Tools to 0.10.3 or later (earlier versions could not start it on the car). If it is up to date, restart the car once; if it stays, reinstall G's TV Tools. |
| YouTube: "needs ... MB free on the head unit" | The browser's first download did not fit. Remove something large from the Store, then open YouTube again. |
| YouTube asks to check that this is not a robot | YouTube is limiting this connection. Try again later. |
| The phone cannot open the Send page | Install **G's TV Tools** from this Store, keep the car on the phone's hotspot, and leave **Send** open. Stop turns it off. |
| Phone mirroring asks for G's TV Tools | Install it from `sl0w-apps/gs-apps`, then open **Phone screen** again. |
| The phone's picture dropped | The Phone page says why. Pick **G's TV** in Screen Mirroring on the iPhone again. To watch a video, start Screen Mirroring first and play the video in its app, rather than using the app's own AirPlay button. |
| No sound | Sound is experimental. Check that the car's volume is up. |

### G's Games

| Problem | What to do |
| --- | --- |
| A game doesn't start | Open **Menu**, or the play page, and read what it says. **Restart emulator** starts the emulator again. If it says G's Games Emulator is missing or too old, install or update it from the Store. |
| A PlayStation game won't start | It needs its BIOS. Open **PlayStation** in the library and send the BIOS from your phone. |
| The phone page won't open | Keep the car on the phone's hotspot and the **Add games** or **Players** page open. **New link** makes a new code. |
| A button does the wrong thing | **Players**, then **Buttons** on that player: set it for that console. |
| No sound, or it breaks up | Check **Sound** in **Menu** and the car's volume. The **Status** lines in **Menu** say what the sound is doing. |
| The game runs slowly | Nintendo 64 and PlayStation games are the most demanding. **Status** in **Menu** shows the speed. |

---

## Questions

**Do the apps need internet all the time?** No. Only to activate, and for lyrics, artwork, video and logo uploads.
Once activated, the apps start without internet.

**Does the license expire?** No. When the car is online, the apps check the license now and then in the background.

**I changed cars.** A code is for one car. See [Getting help](#getting-help) to have it moved.

**How do I update?** In the Store, open **Installed** and tap **Update** or **Update all**. Your settings are kept.

**How do I remove the apps?** Remove them in the Store. To put the cluster and HUD back to stock first, set both
picks to **Stock** and turn **Cluster** off (**Cluster & HUD**).

**Is it safe to use while driving?** G's TV shows video and G's Games plays only in Park. Don't let any app distract
you while driving.

---

## Getting help

Most problems are covered in [Troubleshooting](#troubleshooting). If yours isn't:

1. On G's Dash's **Help** page, open **Cluster report** if the problem is in the cluster or HUD.
2. Reply to your order email with what happened, your car's model and year, and the report file if you have it.

Moving a code to another car is done the same way: reply to your order email.

G's Apps are unofficial and not affiliated with or endorsed by BMW.
