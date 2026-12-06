# Tesla Vision v2.0 — FSD Perception & Neural Control Lab (`vision-lane-assist`)

An interactive computer-vision and autonomous driving simulator built with HTML5 Canvas, Web Audio API, and vanilla JavaScript. Unlike distance-based LIDAR simulations, this system reads raw RGB pixel data directly from the virtual front windshield camera to detect lane lines, read speed limit signs, track surrounding vehicles, and execute emergency braking or lane changes.

**[▶ Live demo](https://davidleedom-ai.github.io/vision-lane-assist/)**

## Key Engineering Features

* **3-Viewport Perception Pipeline:**
  * **Front Camera + HUD:** Renders a 3D perspective highway with dynamic curvature, traffic vehicles, roadside speed signs, and live bounding-box overlays.
  * **Binary Threshold Mask:** Displays the real-time pixel brightness filter used to isolate high-contrast lane markings from road noise.
  * **Bird's-Eye-View (BEV) Metric Grid:** Projects detected camera lane boundaries onto a top-down coordinate space.
* **Traffic Sign Recognition (TSR):** Detects roadside speed-limit signs (`45`, `55`, `65`, `70 MPH`) and automatically adjusts Autopilot cruise speed.
* **Automatic Emergency Braking (AEB) & Cut-In Hazard Testing:** Simulates sudden vehicle cut-ins with visual collision warnings, Web Audio warning chimes, and emergency deceleration.
* **PID Steering Controller & Live Tuning:** Adjust Proportional ($K_p$) and Derivative ($K_d$) gains in real time while watching a live animated steering wheel respond to road curvature.
* **Adverse Weather Stress Testing:** Toggle between **Clear Day**, **Night Headlights**, and **Heavy Rain** modes to test how contrast loss impacts computer vision confidence.

## How to Run
1. Open the [live demo](https://davidleedom-ai.github.io/vision-lane-assist/) or open `index.html` in any modern web browser.
2. Click **Cut-In Hazard (AEB)** to test emergency braking or switch between **Weather** modes.
3. Toggle **Autopilot FSD: ON** off at any time to drive manually using **`A` / `D`** or **Arrow Keys**.

## License

[MIT](LICENSE)
