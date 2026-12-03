# Geotab Integration for Home Assistant

[![hacs_badge](https://img.shields.io/badge/HACS-Default-orange.svg?style=for-the-badge)](https://github.com/hacs/integration)
![GitHub Release](https://img.shields.io/github/v/release/Syax89/geotab-hacs-integration?style=for-the-badge)
![License](https://img.shields.io/github/license/Syax89/geotab-hacs-integration?style=for-the-badge)

A Home Assistant integration for the Geotab fleet management platform. It brings live vehicle position, driving state, diagnostics, active faults, and trip statistics into Home Assistant through the standard UI and HACS.

---

## 🛠 Key Capabilities

* **High-Precision Tracking**: Dedicated `device_tracker` entities providing real-time geographical coordinates for all fleet assets.
* **Diagnostic Trouble Codes (DTC)**: Advanced monitoring of active engine faults with detailed reporting on fault codes, human-readable descriptions, and severity indicators (lamp status).
* **Extended Telematics**: Access to over 30 distinct data points per vehicle, including fuel metrics, tire pressures, and engine health parameters.
* **Fleet Diagnostics**: Optional sensors expose bearing, fuel tank capacity, VIN, device time zone, communication status, low-battery warnings, and enriched last-trip metrics when the vehicle provides them.
* **Historical Aggregation**: Built-in calculation of daily, weekly, and monthly trip statistics, including distance covered, average driving speed, last-trip metrics, and idle time analysis.
* **Internationalization**: Full localization support for English, Italian, German, Spanish, French, Dutch, and Portuguese.

---

## 📊 Data Points & Sensor Organization

Entities are logically categorized to ensure a streamlined user interface and efficient data management:

### Primary Status
* **Odometer**: Total cumulative distance.
* **Fuel Level**: Real-time percentage of remaining fuel.

### Performance & Driving
* **Real-time Velocity**: Current speed in km/h.
* **Fuel Rate**: Instantaneous fuel consumption (L/h).

### Engine Health & Diagnostics
* **Powertrain Metrics**: Engine Speed (RPM), Engine Load, and total Engine Hours.
* **Thermal Management**: Coolant, Oil, and Transmission fluid temperatures.
* **Electrical System**: Real-time battery voltage monitoring.

### Chassis & Environment
* **Tire Pressure Monitoring (TPMS)**: Individual pressure readings for all four wheels (PSI).
* **Environmental Data**: Ambient air temperature.
* **Control Surfaces**: Accelerator and throttle position percentages.

### Trip Statistics
* **Aggregated Metrics**: Daily, weekly, and monthly distance tracking.
* **Operational Analysis**: Trip counts, average driving speed, and weekly idle time reports.
* **Last Journey**: Dedicated last-trip distance, duration, and average-speed sensors.

---

## 🚀 Installation & Deployment

### Home Assistant 2026.11 and later: Marketplace

1. Open **Settings** > **Marketplace** and select **Add from link**.
2. Enter `https://github.com/Syax89/geotab-hacs-integration` and select **Add**. Connect GitHub if prompted. If asked for the repository type, select **Integration**.
3. Open **Geotab** in the Marketplace and select **Install**.
4. Restart Home Assistant, then follow the [configuration steps](#-configuration).

### Home Assistant 2024.11 to 2026.10: HACS

1. Navigate to **HACS** > **Integrations**.
2. Select the overflow menu (three dots) and choose **Custom repositories**.
3. Input the following URL: `https://github.com/Syax89/geotab-hacs-integration`
4. Set the category to **Integration** and click **Add**.
5. Search for **Geotab**, select **Install**, and subsequently **Restart Home Assistant**.

### Manual Deployment

1. Obtain the latest release archive from the [Releases page](https://github.com/Syax89/geotab-hacs-integration/releases).
2. Extract the `custom_components/geotab` directory into your Home Assistant `/config/custom_components/` path.
3. **Restart Home Assistant**.

---

## ⚙️ Configuration

1. Access **Settings** > **Devices & Services**.
2. Select **Add Integration** and search for **Geotab**.
3. Provide the required authentication and connectivity parameters:
   * **Username**: Authorized MyGeotab account email.
   * **Password**: Associated account password.
   * **Database**: Target Geotab database identifier (e.g., `my.geotab.com/database_id`).
   * **Scan Interval**: Frequency of API polling (Minimum: 30 seconds).

*Note: Integration parameters can be modified post-installation via the **Configure** interface.*

### Included Entities

By default the integration creates, for each Geotab vehicle:

* a `device_tracker` entity for live position
* primary sensors such as odometer, fuel level, speed, and last update
* binary sensors for ignition, driving state, and active faults
* optional diagnostic and trip-analysis sensors that can be enabled from the entity registry

### Built-In Service

The integration registers the `geotab.refresh` service, which triggers an immediate refresh for all configured Geotab entries.

---

## 🛡️ Technical Integrity & Security

* **API Optimization**: Utilizes an asynchronous architecture, cached fault metadata, and a reduced trip window to minimize unnecessary API load during high-volume polling.
* **Resilience**: Features a robust circuit breaker mechanism and automated error recovery to handle API outages or connectivity fluctuations gracefully.
* **Privacy**: Implements data masking protocols for sensitive account information within the public-facing user interface.

---

## 🧪 Local Debug

The repository includes `debug_geotab.py` for manual local checks against the Geotab API.

Before running it, export your credentials as environment variables instead of editing the file:

```bash
export GEOTAB_USERNAME="your@email.com"
export GEOTAB_PASSWORD="your-password"
export GEOTAB_DATABASE="your-database"
python3 debug_geotab.py
```

---

## 📖 Further Documentation

For comprehensive technical specifications, automation templates, and advanced troubleshooting, please refer to the [Documentation folder](docs/).

---

## ⚖️ License & Disclaimer

Distributed under the **MIT License**. Refer to the [LICENSE](LICENSE) file for the full legal text.

*Disclaimer: This project is an independent, community-driven integration and is neither affiliated with nor endorsed by Geotab Inc.*
