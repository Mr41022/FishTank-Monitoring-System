
# 🐠 FishTank-Monitoring-System

**FishTank-Monitoring-System** is a smart IoT-enabled Android application built with Flutter that monitors and controls aquarium conditions. It provides real-time temperature tracking, water level visualization, and automated fish feeding — all wrapped in a clean, interactive UI.

---

## 📱 Features

- **🌡️ Temperature Monitoring**
  - Fetches live temperature data from ThingSpeak API
  - Displays temperature in °C and °F with toggle
  - Interactive line chart using `fl_chart` for recent readings

- **💧 Water Level Visualization**
  - Dynamic water level bar with color-coded status: Empty, Low, Medium, High
  - Responsive layout using `GetX` and `GoogleFonts`

- **🐟 Fish Feeding Automation**
  - Displays fish type and feeding cycle
  - Button to initiate feeding cycle (future integration with servo/motor)

- **🎨 UI/UX Highlights**
  - Splash screen integration
  - Animated buttons via `zoom_tap_animation`
  - Loading spinner with `flutter_spinkit`
  - Custom fonts and layout for a polished experience

---

## 🧰 Tech Stack

| Layer        | Tools & Packages                          |
|--------------|-------------------------------------------|
| Frontend     | Flutter, Dart                             |
| State Mgmt   | GetX                                      |
| Charts       | fl_chart                                  |
| Fonts        | google_fonts                              |
| Animations   | zoom_tap_animation, flutter_spinkit       |
| API Comm     | http                                      |
| Backend Data | ThingSpeak IoT Channel                    |

---

## 🔗 API Integration

- **Temperature Data Source**  
  `https://api.thingspeak.com/channels/2278869/fields/1.json?api_key=G2H3PLZLK2IANZ8L&results=5`

- **Data Parsing**  
  - Extracts last 5 readings
  - Converts °C to °F
  - Generates `FlSpot` points for chart rendering



## 🚀 Getting Started

1. **Clone the repo**
   ```bash
   git clone https://github.com/yourusername/FishTank-Monitoring-System.git
   cd FishTank-Monitoring-System
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the app**
   ```bash
   flutter run
   ```

4. **Connect to ThingSpeak**
   - Ensure your ESP32/Arduino is publishing temperature data to the linked channel

---

## 🧪 Future Enhancements

- Integrate feeding motor control via Bluetooth/Wi-Fi
- Add pH and oxygen level sensors
- Push notifications for abnormal tank conditions
- Multi-species support with dynamic feeding profiles

---

## 📸 Screenshots




## 👨‍💻 Author

**Mitali rananavare** — Innovative AI Software Engineer & Systems Architect  
Passionate about building robust, reusable HL7 workflows and smart automation systems.


