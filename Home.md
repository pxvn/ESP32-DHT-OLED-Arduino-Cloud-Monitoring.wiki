

# Welcome to the ESP32-DHT-OLED-Arduino-Cloud-Monitoring Wiki! 🌡️💧

Wikis provide a place in your repository to lay out the roadmap of your project, show the current status, and document software better, together.

## 📜 Table of Contents

1. [Project Overview](#project-overview)
2. [Getting Started](#getting-started)
3. [Installation Guide](#installation-guide)
4. [Usage Instructions](#usage-instructions)
5. [Code Explanation](#code-explanation)
6. [Frequently Asked Questions (FAQ)](#frequently-asked-questions-faq)
7. [Contributing](#contributing)

## 📈 Project Overview

The ESP32-DHT-OLED-Arduino-Cloud-Monitoring project is a comprehensive system for monitoring temperature and humidity using an ESP32 microcontroller, a DHT sensor, and an OLED display. Data is also sent to the Arduino IoT Cloud for remote monitoring. This project demonstrates real-time data acquisition, local display, and cloud integration.

![System Overview](images/system_overview.png)

### Features

- **Real-time temperature and humidity monitoring**
- **OLED display for local data visualization**
- **Remote monitoring through Arduino IoT Cloud**
- **Easy to set up and use**

## 🚀 Getting Started

To get started with this project, you'll need the following hardware components and follow the setup instructions:

### Hardware Required

| Component                  | Quantity |
|----------------------------|----------|
| ESP32 development board    | 1        |
| DHT11 or DHT22 sensor      | 1        |
| 0.96 inch OLED display     | 1        |
| Breadboard and jumper wires| 1 set    |
| USB cable                  | 1        |

![Hardware Setup](images/hardware_setup.png)

### Software Setup

1. **Create an Arduino IoT Cloud Account**:
   - Sign up at [Arduino IoT Cloud](https://create.arduino.cc/iot).
   - Set up your ESP32 device.
   - Create a new Thing and add the necessary variables (temperature and humidity).

2. **Arduino Cloud Editor Setup**:
   - Follow the [Arduino Cloud Editor Setup Guide](https://docs.arduino.cc/arduino-cloud/guides/editor/).

3. **Dashboard Monitoring**:
   - Use the [Arduino IoT Cloud Dashboard](https://docs.arduino.cc/arduino-cloud/guides/overview/) for remote monitoring.

4. **Install Arduino Create Agent**:
   - Follow the [installation instructions](https://create.arduino.cc/getting-started/plugin/welcome).

![Arduino IoT Cloud Setup](images/arduino_cloud_setup.png)

## 🛠️ Installation Guide

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/pxvn/ESP32-DHT-OLED-Arduino-Cloud-Monitoring.git
   cd ESP32-DHT-OLED-Arduino-Cloud-Monitoring
   ```

2. **Open Project in Arduino Cloud Editor**.

3. **Connect the ESP32 to Your Computer** via USB.

4. **Configure and Upload the Code** using the Arduino Cloud Editor.

## 📖 Usage Instructions

1. **Power on the ESP32**:
   - The OLED display will show the current temperature and humidity.

2. **Monitor the Data**:
   - Use the Arduino IoT Cloud dashboard for remote monitoring.

## 💻 Code Explanation

Here is the code that runs on the ESP32, which reads data from the DHT sensor, displays it on the OLED, and sends it to the Arduino IoT Cloud:

```cpp
#include "thingProperties.h"
#include "DHT.h"

#define DHTPIN 4 // Changed to pin 4
#define DHTTYPE DHT11

#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128 // OLED display width, in pixels
#define SCREEN_HEIGHT 64 // OLED display height, in pixels
#define OLED_RESET 4     // Reset pin # (or -1 if sharing Arduino reset pin)
#define SCREEN_ADDRESS 0x3C

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET); // Initialize OLED display object
DHT dht(DHTPIN, DHTTYPE); // Initialize DHT sensor object

void setup() {
  Serial.begin(9600); // Start serial communication
  dht.begin(); // Start DHT sensor

  // This delay gives the chance to wait for a Serial Monitor without blocking if none is found
  delay(1500);

  // Defined in thingProperties.h
  initProperties(); // Initialize Arduino IoT Cloud properties

  // Connect to Arduino IoT Cloud
  ArduinoCloud.begin(ArduinoIoTPreferredConnection);

  // Set debug level
  setDebugMessageLevel(1);
  ArduinoCloud.printDebugInfo();

  // Initialize OLED display
  display.begin(SSD1306_SWITCHCAPVCC, 0x3C);
  display.clearDisplay();
  display.setTextSize(2);
  display.setTextColor(WHITE);
  display.setCursor(0,0);
  display.println("ONLINE\n\n");
  display.display();
}

void loop() {
  ArduinoCloud.update(); // Update Arduino IoT Cloud connection
  float hum = dht.readHumidity(); // Read humidity from DHT sensor
  float temp = dht.readTemperature(); // Read temperature from DHT sensor
  if (isnan(hum) || isnan(temp)) { // Check if the readings are valid
    Serial.println(F("Failed to read from DHT sensor!"));
    return;
  }
  humidity = hum; // Update cloud variable with humidity
  tEMP = temp; // Update cloud variable with temperature

  // Print temperature and humidity to serial monitor
  Serial.print("Temp: ");
  Serial.print(temp);
  Serial.println("°C");
  Serial.print("Hum: ");
  Serial.print(hum);
  Serial.println("%");
  delay(1000);
  
  // Display temperature and humidity on OLED
  display.setTextSize(1);
  display.setCursor(0,20);
  display.print("TemP: ");
  display.print(temp);
  display.println("C\n");
  display.println();
  display.setCursor(0,30);
  display.print("Hum: ");
  display.print(hum);
  display.println("%");
  display.display();
  delay(1000);
}

void onTEMPChange() {
  // Implementation for the onTEMPChange() function
  Serial.println("Temperature changed on IoT Cloud");
}

void onHumidityChange() {
  // Implementation for the onHumidityChange() function
  Serial.println("Humidity changed on IoT Cloud");
}
```

### Code Details

- **Include Libraries**: Necessary libraries for the DHT sensor and OLED display.
- **Define Pins and Settings**: Setup for the DHT sensor and OLED display.
- **Setup Function**:
  - Initializes serial communication for debugging.
  - Begins the DHT sensor.
  - Initializes properties and connects to Arduino IoT Cloud.
  - Initializes the OLED display and shows "ONLINE".
- **Loop Function**:
  - Updates the Arduino Cloud connection.
  - Reads temperature and humidity from the DHT sensor.
  - Updates cloud variables.
  - Prints and displays sensor readings.
- **onTEMPChange & onHumidityChange**: Placeholder functions for handling changes in temperature and humidity reported to the IoT Cloud.

## ❓ Frequently Asked Questions (FAQ)

### How do I troubleshoot connection issues?

Ensure the ESP32 is properly connected to your Wi-Fi network and that the credentials are correct. Also, verify that the Arduino IoT Cloud setup is correct and the device is online.

### What should I do if the sensor readings are invalid?

Check the connections between the DHT sensor and the ESP32. Make sure the sensor is correctly wired and the pin definitions in the code match your setup.

## 🤝 Contributing

We welcome contributions! Please fork this repository, create a new branch, and submit a pull request with your changes. For major changes, please open an issue first to discuss what you would like to change.

---

This wiki format is clear, organized, and up-to-date, making it easy for others to navigate and contribute to your project.