# Exhaust Synth

**Try it:** https://xanadu-delta-seven.github.io/exhaust-synth/

A browser synthesizer for engine and exhaust sound. Nothing is sampled: every pulse is computed live from engine speed and load, using a simplified physical model of the engine, headers, pipes and mufflers. It's one self-contained HTML file with no dependencies.

Two engines:

- **Cross-plane V8:** a cammed LS with long-tube headers, or a '60s V8 on cast manifolds. An optional roots-type blower adds supercharger whine.
- **Subaru EJ (older STI):** unequal-length headers, which give it the boxer burble, plus the turbine's damping effect on the exhaust.

You can listen from **behind the car** or **in the cabin**. Behind the car, you can stand centred, where the two banks blend into one smooth note, or next to one tailpipe, where you hear one bank's lumpier beat.

The reference V8 sound is a classic muscle-car idle: the **Muscle car idle ('68 Hemi)** preset was fitted to a recording of a '68 Charger 426 Hemi, filmed from behind the car.

It started as a sound study for a DIY off-road EV muscle car, where the goal is to play it through the car's speakers from a phone.

## Modes

| Mode | What it does |
|---|---|
| **Drive** | Hold the pedal (or the space bar). A simulated driver works the gearbox: clutch, lever, rev-matching, missed shifts, the lot. Let go to brake and hear the downshifts. |
| **Rev** | Neutral. Tap for blips, hold to hit the limiter, or leave it alone to hear the idle lope. |
| **Manual** | Set engine speed and load yourself with the first two sliders. |
| **Car** | Engine speed and pedal come from a real car through a Bluetooth LE OBD-II adapter, or from a simulated car for testing. |

Click **Start audio** first. Browsers won't play sound until you interact with the page.

## In a real car (iPhone, CarPlay, OBD-II)

1. Get a **Bluetooth LE** OBD-II adapter based on the ELM327 (tested target: Veepeak OBDCheck BLE). Older "Bluetooth Classic" adapters can't be reached from a web page.
2. iPhone Safari has no Web Bluetooth, so open the page in **Bluefy** (a free browser with Web Bluetooth). On a computer or Android phone, Chrome or Edge work.
3. Plug the adapter in, switch the car on, choose **Car → Connect adapter**, and pick the adapter.
4. With the phone on CarPlay, the sound plays through the car's speakers. On iPhone, turn silent mode off.

The adapter is polled for engine speed and accelerator position, and the synth predicts ahead to hide the adapter's lag. **Car mode only reads data; it never writes to the car.** Keep your eyes on the road and set the volume before you drive.

## How it works (short version)

- **Firing:** each cylinder fires on its real firing order and angle. Cycle-to-cycle variation, cam lope, partial burns at idle and firing jitter keep it from sounding mechanical.
- **Gas flow:** each pulse reaches the tailpipe as a rounded swell, the piston keeps pushing gas between firings, and soft turbulence rides on the flow. The idle breathes like a wind instrument instead of thumping like a drum. Each firing also has a small bright crack that leaks through the mufflers at idle.
- **Headers:** runners with reflections, unequal lengths (EJ), and position-dependent paths on cast log manifolds.
- **Crossover:** none, H-pipe, X-pipe or single pipe.
- **Stopped-pipe resonance:** the exhaust is closed at the valves and open at the tailpipe, so it rings only on odd modes, like a stopped organ pipe. That's the hollow hum between firings at idle. Fast gas flow weakens the ring.
- **Mufflers, tailpipe and listener:** muffler filters, radiation from the tailpipe, the close-up low end of the exhaust jet, and the ground. In the cabin, body boom, pipe and floor rumble, engine vibration, and road and wind noise take over.
- **Drivetrain:** two inertias (engine and car) joined by a friction clutch, and a shift sequence: clutch in, lever, optional double-clutch and blip, clutch out. Synchro grind, driveline clunk, judder and shuffle are included, and each shift is randomised so no two are alike.

The model was calibrated against real recordings: shift timing and rev sag, the balance of engine harmonics, bass versus mids, hiss versus tone, and idle character. The muscle-car idle preset was found by an automatic search that scored hundreds of variations against the reference recording.

## Settings

Most sliders have a one-line explanation under them. The **Current settings** box at the bottom shows the whole setup as text, and **Copy settings** lets you save or share a sound. Your last setup is remembered in this browser.

## License

MIT. See [LICENSE](LICENSE).
