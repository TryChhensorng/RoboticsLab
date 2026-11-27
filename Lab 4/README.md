# Robotics Lab 4 — WiFi Robot Car with Manual & Automatic Mode

An ESP32 4-motor robot car that is controlled over WiFi through simple HTTP requests.
It has two modes:

- **Manual** — you drive the car by calling URLs (`/forward`, `/left`, …).
- **Automatic** — the car drives forward by itself and turns left when the ultrasonic sensor sees an obstacle closer than 30 cm.

Source: [`robotic_lab4.ino`](robotic_lab4.ino)

## Flowchart

![Program flowchart](flowchart.png)

## Hardware

| Part | Pins |
|---|---|
| Motor 1 | PWM 33 (LEDC ch 4), DIR 25 / 26 |
| Motor 2 | PWM 14 (LEDC ch 5), DIR 32 / 27 |
| Motor 3 | PWM 5 (LEDC ch 6), DIR 21 / 18 |
| Motor 4 | PWM 19 (LEDC ch 7), DIR 23 / 22 |
| Ultrasonic sensor (HC-SR04) | TRIG 13, ECHO 39 |
| Servo | 17 (set to 90° at startup) |

PWM runs at 20 kHz with 8-bit resolution, so speed is a value from **0 to 255** (default `70`).

**Libraries:** `WiFi.h`, `WebServer.h` (built into the ESP32 core) and `ESP32Servo`.
The code uses `ledcSetup` / `ledcAttachPin`, which needs **ESP32 Arduino core 2.x**.

## How it works

### 1. Setup
1. Start Serial at 115200 baud.
2. Connect to WiFi (`ssid` / `password` at the top of the sketch) and wait until connected, printing `.` every 500 ms.
3. Print the ESP32's IP address — you need this to send commands.
4. Configure motor direction pins, PWM channels, ultrasonic pins and the servo.
5. Register the HTTP routes and start the web server on port 80.

The car starts in mode `NONE`, so **nothing moves until you choose a mode**.

### 2. Main loop
Every loop does two things:
1. `server.handleClient()` — answers any HTTP request that came in.
2. `AutoMode::run()` — does obstacle avoidance, but only when the mode is `AUTOMATIC`.

### 3. Manual mode
Each move route first checks that the mode is `MANUAL`. If not, it replies `403 Not in manual mode`.
Otherwise it runs the motor function and replies `200`.

- **Forward / Backward** — all four wheels spin the same direction.
- **Left / Right** — one side goes forward, the other backward, so the car spins in place.
- **Stop** — PWM set to 0 and all direction pins LOW.

Switching to manual mode also calls `stopMotors()`, so the car stops when you leave auto mode.

### 4. Automatic mode (obstacle avoidance)
1. If the car is **not** currently avoiding:
   - `readDistance()` sends a 10 µs pulse on TRIG and measures the echo with a 30 ms timeout.
     Distance = `duration × 0.0343 / 2` cm. No echo returns `999` (treated as "clear").
   - **Distance < 30 cm** → stop, wait 50 ms, start turning left, remember the start time, set `avoiding = true`.
   - **Otherwise** → move forward.
2. If the car **is** avoiding:
   - Keep turning until **600 ms** have passed, then stop and set `avoiding = false`.
   - The next loop measures distance again.

The turn uses `millis()` instead of `delay()`, so the web server keeps responding during the turn and you can switch back to manual at any time.

## HTTP API

Replace `<IP>` with the address printed on the Serial Monitor.

| Request | What it does | Response |
|---|---|---|
| `GET /mode?value=manual` | Switch to manual, stop motors | `200 Manual mode` |
| `GET /mode?value=auto` | Switch to automatic | `200 Auto mode` |
| `GET /mode?value=xyz` / no value | — | `400 Unknown mode` / `400 Missing value` |
| `GET /speed?value=120` | Set motor speed (0–255) | `200 Speed set` |
| `GET /forward` | Drive forward (manual only) | `200 Forward` or `403` |
| `GET /backward` | Drive backward (manual only) | `200 Backward` or `403` |
| `GET /left` | Spin left (manual only) | `200 Left` or `403` |
| `GET /right` | Spin right (manual only) | `200 Right` or `403` |
| `GET /stop` | Stop (manual only) | `200 Stop` or `403` |

Example from a terminal or browser:

```bash
curl "http://<IP>/mode?value=manual"
curl "http://<IP>/speed?value=120"
curl "http://<IP>/forward"
curl "http://<IP>/stop"
curl "http://<IP>/mode?value=auto"
```

A new speed applies on the next move command, not to a move that is already running.

## Running it

1. Install the **ESP32Servo** library in the Arduino IDE.
2. Edit `ssid` and `password` for your network.
3. Select your ESP32 board and port, then upload.
4. Open the Serial Monitor at **115200** baud and note the IP address.
5. Make sure your phone/laptop is on the same WiFi, then send the requests above.
