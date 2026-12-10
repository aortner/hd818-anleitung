---
title: HD812/818 with AgOpenWeb – Vector bridge
lang: en
---

This manual shows how the HD812/HD818 steers with **AgOpenWeb** instead of Vectoris Pro. The app **Vector-Brücke** (Vector bridge) connects AgOpenWeb to the steering hardware. Operating Vectoris Pro is described in the [user manual](../../en/), installation in the [installation manual](../../hardware/en/).

The app itself is in German. The button names are given in German with the English meaning.

# 1. What the Vector bridge does

AgOpenWeb is the successor of AgOpenGPS and runs directly on the terminal. The Vector bridge connects AgOpenWeb to the existing hardware:

- **GNSS antenna with tilt sensor** → position, heading and roll to AgOpenWeb
- **Steering motor** → steering angle to AgOpenWeb, steering commands from AgOpenWeb to the motor
- **RTK correction data** (NTRIP in AgOpenWeb) → to the antenna

The Huida software (Vectoris Pro) stays installed. While the bridge is running, it is paused. **After restarting the terminal, Vectoris Pro runs again**; the bridge does not start by itself.

# 2. Requirements

- HD812 or HD818, installed according to the [installation manual](../../hardware/en/)
- Bridge and AgOpenWeb set up on the terminal (done by RTK4U)
- Wi-Fi or mobile internet for RTK correction data and updates

## 2.1 Mobile internet (SIM card)

AgOpenWeb needs internet for RTK correction data (NTRIP) and updates. In the field it comes via the SIM card in the terminal. This is set **once in Vectoris Pro** before starting the bridge:

1. In Vectoris Pro, tap the **status icons** at the top right, then **Mobile network**.
2. For the SIM card, select **default network**. It does not matter which slot the card is in: only a slot with a card inserted is shown.

> **Note:** The operator is shown as **China Mobile**, even with a European SIM card. This is correct, not an error.

The setting is kept and also applies while AgOpenWeb is running.

# 3. The app „Vector-Brücke“

Open the app with its icon on the terminal. Opening it starts nothing; it only shows the status.

![Vector bridge app, main page](../../bilder/bruecke/app.png)

| Button | What it does |
|---|---|
| **Brücke starten + AgOpenWeb** (start bridge + AgOpenWeb) | Pauses Vectoris Pro, starts the bridge and then opens AgOpenWeb. If the bridge is already running, it only opens AgOpenWeb. |
| **Lenkwinkel: …** (steering angle) | Where the steering angle comes from, see chapter 3.1. Can only be changed while the bridge is stopped; applies from the next start. |
| **AgOpenWeb öffnen** (open AgOpenWeb) | Switches back to AgOpenWeb, e.g. after checking the status. |
| **Brücke stoppen (Motor frei)** (stop bridge, motor released) | Stops the bridge after a confirmation. The steering motor is then released; AgOpenWeb no longer steers. |
| **Zurück zu Huida (Neustart)** (back to Huida, restart) | Restarts the terminal. Vectoris Pro runs again afterwards. |
| **AgOpenWeb aktualisieren (GitHub)** (update AgOpenWeb) | Lists the available AgOpenWeb versions and installs the selected one. Settings and fields are kept. |
| **Brücke aktualisieren** (update bridge) | Looks for a new version of the Vector bridge and installs it. The app restarts afterwards. |
| **Anzeige: … dpi** (display) | Changes the display size, see chapter 3.2. |
| **Status aktualisieren** (refresh status) | Shows whether the bridge is running and the latest messages. |

> **Note:** Steering angle source, display and both updates only work while the **bridge is stopped**. The tractor must be standing still.

## 3.1 Steering angle source

| Setting | Meaning |
|---|---|
| **Encoder (Lenkrad)** (steering wheel) | Steering angle from the steering motor. **Recommended**; the system has been tested on the tractor with it. |
| Gyro (Radwinkel-IMU) (wheel angle IMU) | Steering angle from the wheel angle sensor on the wheel (if fitted). Still being tested. |
| Fusion (Encoder + Gyro) | Combination of both. Still being tested. |

With the encoder, the bridge learns the zero point (wheels straight) by itself while driving, see chapter 4.4.

## 3.2 Display size

AgOpenWeb needs more space than the terminal's original setting gives. With **Anzeige** you choose a smaller scale (60–125 % of the original); the resolution stays the same. On the HD818, **240 dpi** (original 320) has proven itself. The setting is kept after a restart and also applies to Vectoris Pro. „Original“ resets it.

## 3.3 Updates

- **AgOpenWeb:** button „AgOpenWeb aktualisieren (GitHub)“. The list shows which version is currently installed. The newest version is not always the best: if a version works well, you can stay with it.
- **Bridge:** button „Brücke aktualisieren“. If there is no new version, the app reports „Brücke ist aktuell“ (bridge is up to date).

Then start the bridge as usual with **Brücke starten + AgOpenWeb**.

# 4. Setting up AgOpenWeb

The settings are made once per tractor. In AgOpenWeb they are under **Vehicle Configuration** and **Auto Steer Configuration**.

## 4.1 Network (subnet 127.0.0.x)

The bridge and AgOpenWeb both run on the terminal and talk to each other via the internal address **127.0.0.x**. AgOpenWeb must therefore be set to this subnet. Without it, AgOpenWeb gets no position and does not steer.

1. Open **Network IO** in AgOpenWeb.
2. Under **Subnet**, set the three fields to **127** . **0** . **0**.
3. Press **Send Subnet to Modules** and confirm. Only then is the subnet saved.
4. Check with the bridge running: tap **Modules** at the top of AgOpenWeb. **GPS**, **IMU** and **AutoSteer** are green, IMU and AutoSteer with the address 127.0.0.1. „Machine: Not detected“ is correct.

![Module status in AgOpenWeb](../../bilder/bruecke/aow-module.png)

## 4.2 Vehicle

| Setting | What to enter |
|---|---|
| **Wheelbase** | Distance front axle – rear axle in m. The bridge needs it to learn the zero point. |
| **Antenna height** | Height of the antenna above the ground (usually about 3 m on tractors). |
| Antenna position | Offset of the antenna from the rear axle, as in AgOpenGPS. |

## 4.3 Steering (Auto Steer Configuration)

Proven starting values from the tractor test:

| Setting | Starting value | Note |
|---|---|---|
| Steering algorithm | Pure Pursuit | |
| **Proportional Gain** | 50 | If the tractor steers sluggishly, increase; if it oscillates, decrease. |
| **Minimum To Move** (low PWM) | 15 | |
| Integral | 0 | |
| **Counts Per Degree** | see below | |

**Counts Per Degree:** After a few steady curves the bridge suggests a value in its status (`CPD-Vorschlag`, via the button „Status aktualisieren“ in the app). Enter this value in AgOpenWeb. The bridge does not change it by itself.

> **Important:** Press **Save** after every change to the steering settings. Only then does the bridge receive the new values.

## 4.4 Zero point (wheels straight)

With the encoder steering angle, you do not need to set the zero point. The bridge learns it while driving:

- from about 3 km/h, on a straight stretch, with the steering wheel steady
- after about **3 seconds** of straight driving it is learned

Until then, auto steering does **not** engage while driving. So after starting, drive straight for a short distance first.

**Zero WAS** in AgOpenWeb restarts the learning. While auto steering is engaged, it shifts the zero point without a jump.

## 4.5 Hands on the steering wheel (current sensor)

When the driver grips the steering wheel, the motor current rises. The bridge then switches off the steering, like an AIO steering system.

1. In the tab with the sensor icon (Turn Sensors), set **Current Turn** to **Enable**.
2. Set the **trip point**. Starting value **22 %** (≈ 5.6 A, 1 % ≈ 0.25 A).
3. Press **Save**.
4. Check on the tractor: with steering engaged, hold the steering wheel. Steering must switch off after about half a second. If it switches off during normal steering, raise the trip point.

The bridge keeps the trip point after a restart. After switching off, the motor stays released until steering is engaged again.

# 5. Safety

> **Warning:** Auto steering does not replace the driver. The driver must be able to intervene at any time and stay alert for people and obstacles in the path.

- The steering motor is released when the bridge is stopped, crashes or no longer receives commands from AgOpenWeb (after 0.3 s).
- Always enable the current sensor (chapter 4.5) and test it on the tractor.
- In **Free Drive** mode (steering test in AgOpenWeb), only the bridge switches off on overcurrent, not AgOpenWeb itself.
- Updates and switching only while standing still. The app does not allow them while the bridge is running.
- In AgOpenWeb on the terminal, **do not enable ISOBUS/virtual terminal**: AgOpenWeb 26.7.1 crashes at startup with it.

# 6. Troubleshooting

| Problem | Cause and remedy |
|---|---|
| No internet, NTRIP does not connect | In Vectoris Pro, select the default network under Mobile network (chapter 2.1). „China Mobile“ shown there is correct. |
| Vectoris Pro runs after switching on | Normal. The bridge does not start by itself: open the app, **Brücke starten + AgOpenWeb**. |
| „Brücke startet nicht“ (bridge does not start) | Press **Status aktualisieren** and check the last lines. Restart the terminal and try again. If the error persists, send a photo of the status to RTK4U. |
| AgOpenWeb has no position, GPS or AutoSteer red under **Modules** | Subnet not set to 127.0.0 (chapter 4.1), or the bridge is not running (app, **Status aktualisieren**). |
| Steering does not engage while driving | Zero point not learned yet: drive straight for a few seconds (chapter 4.4). |
| Steering sluggish or oscillating | Adjust Proportional Gain (chapter 4.3), check Counts Per Degree. |
| Steering switches off during normal steering | Current sensor trip point too low (chapter 4.5). |
| Map in AgOpenWeb stays empty after changing the display | Reopen AgOpenWeb via **Brücke starten + AgOpenWeb**. |
| The old version still runs after „Brücke aktualisieren“ | Stop the bridge and start it again. |
| Steering angle/display cannot be changed | Only while the bridge is stopped: first **Brücke stoppen (Motor frei)**. |
| Back to the original software | **Zurück zu Huida (Neustart)** or switch the terminal off and on. |
