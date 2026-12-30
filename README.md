# distance-tracker
A phone web app that tracks distance, time, average speed and pace, with a graph.

- **GPS**: distance from location.
- **Steps**: distance estimated from the accelerometer and gyroscope. Calibrate it with a known distance.
- **Both**: GPS, with steps filling in when the signal is weak.
- **Laps**: tap once per lap of a known length.

Activities are stored only in your browser. Keep the screen on while tracking.
The whole app is `index.html`; there is no build step.

## Sensor array (`sensors/`)

Sci-fi console showing the phone's accelerometer, gyroscope and compass live: plots, numbers, vibration spectrum,
artificial horizon, and a rotatable 3D map of estimated path, velocity, force and magnetic direction.
iPhone browsers give only a compass heading, so magnetic x, y, z there are a calculated direction, not field strength.

The Filters menu has low-pass, high-pass and median filters, phone or room axes, rate of change, running total,
a zero point, units and plot settings. Peak force, the compass and the 3D map use unfiltered readings.

The Lab view button swaps the console look for a plain dark one with time axes; TNG switches back.

The Motion screen plots velocity and position integrated from acceleration, zeroing velocity whenever the phone is still.

The Light screen estimates lux and cd/m² from a photo's shutter, aperture and ISO plus its pixel brightness. Photos are read on the phone and not uploaded or kept. Continuous reading takes a still about once a second with ImageCapture.takePhoto (iOS 18.4+); without exposure data it falls back to relative brightness.
