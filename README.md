# Timegrapher

A free web timegrapher for adjusting mechanical clocks — balance-wheel and pendulum.
It listens through the phone's microphone (or analyses a recording), measures the beat rate,
shows how many seconds or minutes per day the clock gains or loses, checks tick‑tock evenness
(beat error), and says which way to adjust.

**Open it:** https://andriju.github.io/timegrapher/

Interface: English (default), Русский, Română — switch in the top-right corner.

## How to use

1. Open the link in Chrome or Opera on the phone and choose **Balance wheel** or **Pendulum**.
2. Tap **Listen**, allow the microphone, and press the phone's microphone (usually at the bottom) against the clock case.
   Use the oscilloscope to find the spot where each beat rises clearly above the red threshold.
3. Set the **target rate** (beats per hour): pick a preset, calculate it from the gear teeth, or work it back from how much the clock drifted in a day.
4. After 20–30 seconds the daily rate and adjustment advice appear.
5. Before working on the clock tap **⏸ Pause** (screwdriver noise and breathing are ignored), then **▶ Resume**: a new measurement starts and the change against the reading before the pause is shown. Use **↺ Reset** after moving the phone or a loud noise.
6. Save measurements to the clock log to see how much each adjustment changed the rate.
7. For long-term behaviour set the beat tape window (60 s up to 3 h) and switch to **Rate over time**.

8. The trigger threshold (red line on the oscilloscope) is **Auto** by default. Switch to **Manual** to fix it yourself — drag the line or use the slider — when a steady noise keeps crossing it. On a recording, changing it re-analyses the file.

Tap any reading (or the ⓘ buttons) for what it means, how it's measured and what's normal.

Tip: in the browser menu choose **Add to Home screen** to open it like an app.

## Notes

- Live listening works only from an `https://` address (this page). Opened as a downloaded file, browsers block the microphone without asking.
- Without live mode, record 1–2 minutes of ticking with the phone's voice recorder and use **Open recording**.
- The clock log is stored only in that phone's browser; use **Log backup** to copy it somewhere safe.
- The phone's own clock is usually accurate to 2–4 s/day; calibrate against a quartz clock in Settings for better accuracy.
- Balance amplitude is not measured.

Everything runs in the browser; no audio leaves the phone.
