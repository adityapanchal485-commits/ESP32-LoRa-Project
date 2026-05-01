# 📡 LoRa Wireless Switch Control (SX1262 + ESP32)

Control an LED wirelessly over LoRa using two ESP32 boards and SX1262 modules. Press a physical switch on the **Master** and the **Slave** responds by toggling an LED — no Wi-Fi or Bluetooth needed.

---

## 📁 Project Structure

```
LoRa-Switch-Control/
├── master/
│   └── master.ino       # Transmitter — reads switch, sends command
├── slave/
│   └── slave.ino        # Receiver — listens and controls LED
├── docs/
│   └── wiring.md        # Pin connections for both boards
└── README.md
```

---

## 🛒 Hardware Required

| Component              | Quantity |
|------------------------|----------|
| ESP32 Dev Board        | 2        |
| SX1262 LoRa Module     | 2        |
| Toggle / Push Switch   | 1        |
| LED                    | 1        |
| 220Ω Resistor          | 1        |
| Jumper Wires           | As needed |
| Breadboard             | 1–2      |

---

## ⚙️ Pin Connections

### Both Master & Slave — ESP32 ↔ SX1262

| ESP32 Pin | SX1262 Pin |
|-----------|------------|
| GPIO 5    | NSS (CS)   |
| GPIO 26   | DIO1       |
| GPIO 14   | RST        |
| GPIO 25   | BUSY       |
| GPIO 23   | MOSI       |
| GPIO 19   | MISO       |
| GPIO 18   | SCK        |
| 3.3V      | VCC        |
| GND       | GND        |

### Master — Switch

| ESP32 Pin | Component      |
|-----------|----------------|
| GPIO 27   | Switch leg 1   |
| GND       | Switch leg 2   |

> Uses `INPUT_PULLUP` — no resistor needed.

### Slave — LED

| ESP32 Pin | Component               |
|-----------|-------------------------|
| GPIO 2    | LED Anode via 220Ω resistor |
| GND       | LED Cathode             |

See [`docs/wiring.md`](docs/wiring.md) for full ASCII diagrams.

---

## 📦 Library Required

Install **RadioLib** via Arduino IDE Library Manager:

1. Open Arduino IDE
2. Go to **Sketch → Include Library → Manage Libraries**
3. Search for `RadioLib`
4. Install by **Jan Gromeš**

---

## 🚀 How to Flash

### Master
1. Open `master/master.ino` in Arduino IDE
2. Select your ESP32 board and correct COM port
3. Click **Upload**
4. Open Serial Monitor at **115200 baud** — you should see `MASTER READY`

### Slave
1. Open `slave/slave.ino` in Arduino IDE
2. Select your ESP32 board and correct COM port
3. Click **Upload**
4. Open Serial Monitor at **115200 baud** — you should see `SLAVE READY`

---

## 🔧 Configuration

| Setting       | Default  | Notes                                      |
|---------------|----------|--------------------------------------------|
| Frequency     | `433.0`  | Change to `868.0` (EU) or `915.0` (US/AU) |
| Switch Pin    | `27`     | Master board                               |
| LED Pin       | `2`      | Slave board (built-in LED on most ESP32s)  |

> ⚠️ Both Master and Slave **must use the same frequency**.

---

## 📡 How It Works

```
[Switch Pressed]
      │
      ▼
  MASTER ESP32
  Reads GPIO 27
      │
      ▼
  SX1262 Transmits
  "LED_ON" or "LED_OFF"
      │
      ▼  (LoRa RF ~433 MHz)
      │
      ▼
  SX1262 Receives
      │
      ▼
  SLAVE ESP32
  Parses command
      │
      ▼
  GPIO 2 HIGH/LOW
      │
      ▼
   [LED toggles]
```

---

## 🐛 Troubleshooting

| Problem                        | Solution                                              |
|--------------------------------|-------------------------------------------------------|
| `LoRa init failed`             | Check SPI wiring — especially CS, MOSI, MISO, SCK    |
| Slave receives nothing         | Confirm both boards use the **same frequency**        |
| Garbled Serial output          | Set Serial Monitor baud rate to **115200**            |
| Switch not triggering          | Ensure switch is connected to GPIO 27 and GND         |
| LED always ON/OFF              | Check LED polarity and resistor value                 |

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

## 🙌 Credits

Built with [RadioLib](https://github.com/jgromes/RadioLib) by Jan Gromeš.
