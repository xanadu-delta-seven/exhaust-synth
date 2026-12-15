# Exhaust Synth

**Try it:** https://xanadu-delta-seven.github.io/exhaust-synth/

A browser synthesizer for engine and exhaust sound. Nothing is sampled: every pulse is computed live from engine speed and load, using a simplified physical model of the engine, headers, pipes and mufflers. It's one self-contained HTML file with no dependencies.

Two engines:

- **Cross-plane V8:** a cammed LS with long-tube headers, or a '60s V8 on cast manifolds. An optional blower adds supercharger whine, with presets fitted to a GT500 TVS, a Mini R53, the Mad Max Interceptor (a replica's real 6-71, and the film's dubbed whine) and a Hellcat's IHI twin-screw (stock, and with a smaller pulley). Measured on Hellcat recordings, the whine is mostly one clean tone, and the engine wobbles it mainly once per engine cycle, a slow warble; the firing-rate part is small. The model follows that rather than buzzing at the firing rate. A close-mic engine-bay recording (Sonniss) showed what else makes it sound alive: each harmonic drifting a few dB on its own, a slow pitch wander, short reflections the rising harmonics swell and fade through, and a broad rush of air under boost. Each has its own control (Timbre drift, Pitch wander, Reflections, Air rush). A Hellcat Redeye recording added two more: in the cabin the whine's second harmonic sits only 6 to 7 dB under its base tone (Second harmonic), and at full throttle the cabin booms at the 2nd and 3rd engine orders, nearly as loud as the firing note, while at idle they are 30 to 50 dB down (Full-throttle drone, under Listening).
- **Subaru EJ (older STI):** unequal-length headers, which give it the boxer burble, plus the turbine's damping effect on the exhaust.

You can listen from **behind the car** or **in the cabin**. Behind the car, you can stand centred, where the two banks blend into one smooth note, or next to one tailpipe, where you hear one bank's lumpier beat.

The reference V8 sound is a classic muscle-car idle: the **Muscle car idle ('68 Hemi)** preset was fitted to a recording of a '68 Charger 426 Hemi, filmed from behind the car.

For driving, the **'68 big-block chase car** engine preset and the **'68 chase car (Bullitt shifts)** gearbox preset are modelled on the car chase in *Bullitt* (1968). The engine's harmonic balance was fitted to a steady stretch of the chase soundtrack. The shifts were measured from the film: the driver short-shifts a close-ratio 4-speed at about 2,700 rpm and is back on the throttle before the clutch bites, so the revs sag, flare back up with a bark, then get dragged down to the new gear.

It started as a sound study for a DIY off-road EV muscle car, where the goal is to play it through the car's speakers from a phone.

## Modes

| Mode | What it does |
|---|---|
| **Drive** | Hold the pedal. It's analogue: the further right you press, the more throttle, and you can slide while holding. The space bar floors it, and keys 1 to 9 hold 10 to 90 %. A simulated driver works the gearbox: clutch, lever, rev-matching, missed shifts, the lot. Let go to brake and hear the downshifts. |
| **Rev** | Neutral. Tap for blips, hold part throttle to keep the revs up, floor it to hit the limiter, or leave it alone to hear the idle lope. |
| **Manual** | Set engine speed and load yourself with the first two sliders. |
| **Car** | Engine speed and pedal come from a real car through a Bluetooth LE OBD-II adapter, or from a simulated car for testing. |

Click **Start audio** first. Browsers won't play sound until you interact with the page.

## In a real car (iPhone, CarPlay, OBD-II)

1. Get a **Bluetooth LE** OBD-II adapter based on the ELM327 (tested target: Veepeak OBDCheck BLE). Older "Bluetooth Classic" adapters can't be reached from a web page.
2. iPhone Safari has no Web Bluetooth of its own. Either install the free **beacio** Safari extension (iOS 18 or later; Settings → Apps → Safari → Extensions → beacio, on, Allow on Every Website) and use Safari, or open the page in **Bluefy** (a free browser with Web Bluetooth, which nags about Low Data Mode). On a computer or Android phone, Chrome or Edge work.
3. Plug the adapter in, switch the car on, choose **Car → Connect adapter**, and pick the adapter. With **Adapter: Remember it** (the default), the page opens in Car mode next time, **Start audio** opens the connection as well, and setting the adapter up takes about a second. Chrome or Edge on a computer or Android goes straight to the adapter with no list; on iPhone you pick it from the list each time, because iPhone browsers only open Bluetooth from a tap.
4. With the phone on CarPlay, the sound plays through the car's speakers. On iPhone, turn silent mode off.
5. Keep the page on screen (the phone pauses background pages and the adapter drops). Tap **Dark screen** while driving: a black screen costs an OLED phone almost nothing, so it runs cooler. In Bluefy, the "Low Data Mode" notice doesn't affect the page, which needs the internet only to load.

The adapter is polled for engine speed, road speed and accelerator position, most often for whichever the sound is following, two at a time where the car allows it, and the synth predicts ahead to hide the adapter's lag. The page waits for the adapter to finish each reply before asking again, as the ELM327 needs, and takes late replies rather than discarding them. If readings stop or the Bluetooth link drops, it reconnects by itself, and says so in amber or red on the Car panel, the dark screen and the Car button in the jump bar. If the link freezes without dropping (iOS can take 10 to 20 seconds to notice), a Bluetooth send that doesn't finish within a second sets off a restart straight away. While readings are missing, the sound holds for 3 seconds, then eases to idle until they return. If the car itself stops answering (ignition off), the page says so and tries again every 10 seconds, then stops after 2 minutes (or after 5 minutes of not getting the adapter back at all), so it doesn't keep a parked car's electronics or the phone's screen awake. The **Connection log** at the bottom of the Car panel records connects, dropouts, gaps while the page was in the background, and reply speeds every 20 seconds, with the time of day, so a bad drive can be looked at afterwards. If the sound crackles after plugging into CarPlay or headphones, press Stop audio, then Start audio: that rebuilds the audio at the phone's new sample rate. **Car mode only reads data; it never writes to the car.** Keep your eyes on the road and set the volume before you drive.

Through a car's speakers, the real cabin adds its own bass boom, and road and wind noise bury the synth at speed, so idle can seem louder than full throttle. To balance it, start from the **In the car (tuned in the cabin)** preset, turn **Cabin boom** down to about 0.3, and set **Louder with road speed** to about +6 dB.

## How it works (short version)

- **Firing:** each cylinder fires on its real firing order and angle. Cycle-to-cycle variation, cam lope, partial burns at idle and firing jitter keep it from sounding mechanical.
- **Gas flow:** each pulse reaches the tailpipe as a rounded swell, the piston keeps pushing gas between firings, and soft turbulence rides on the flow. On a lift at speed the pistons still sweep every cylinder out, so the note drops a few dB instead of falling into a hole (the **Lift-off loudness** slider). The idle breathes like a wind instrument instead of thumping like a drum. Each firing also has a small bright crack that leaks through the mufflers at idle.
- **Headers:** runners with reflections, unequal lengths (EJ), and position-dependent paths on cast log manifolds.
- **Crossover:** none, H-pipe, X-pipe or single pipe.
- **Stopped-pipe resonance:** the exhaust is closed at the valves and open at the tailpipe, so it rings only on odd modes, like a stopped organ pipe. That's the hollow hum between firings at idle. Fast gas flow weakens the ring.
- **Mufflers, tailpipe and listener:** muffler filters, radiation from the tailpipe, the close-up low end of the exhaust jet, and the ground. In the cabin, body boom, pipe and floor rumble, engine vibration, and road and wind noise take over.
- **Drivetrain:** two inertias (engine and car) joined by a friction clutch, and a shift sequence: clutch in, lever, optional double-clutch and blip, clutch out. The driver can double-clutch every shift or only coming down, blip past the right revs and let the clutch drag them back, change up and down early or late, and get back on the throttle before the clutch bites. A car-weight setting slows the revs in each gear. Synchro grind, driveline clunk, judder and shuffle are included, and each shift is randomised so no two are alike.

The model was calibrated against real recordings: shift timing and rev sag, the balance of engine harmonics, bass versus mids, hiss versus tone, and idle character. The muscle-car idle preset was found by an automatic search that scored hundreds of variations against the reference recording.

## Settings

Most sliders have a one-line explanation under them. The **Current settings** box at the bottom shows the whole setup as text, and **Copy settings** lets you save or share a sound. Your last setup is remembered in this browser.

## License

MIT. See [LICENSE](LICENSE).
