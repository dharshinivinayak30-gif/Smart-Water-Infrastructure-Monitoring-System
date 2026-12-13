# Smart Water Infrastructure Monitoring System

**Team ID:** 95  
**Domain:** Water Security  
**Tagline:** Detect. Predict. Prevent.

## Problem Statement

Underground water pipelines can develop hidden leaks, pressure abnormalities and structural weaknesses before the damage becomes visible. In many water-distribution networks, these problems are discovered only after substantial water loss, reduced supply pressure, road damage, public complaints or a major pipeline failure. Manual inspection is time-consuming and may not identify problems early across a large network. This can lead to water wastage, higher maintenance costs and unreliable water supply. A continuous monitoring approach is needed to identify unusual pipeline behaviour early and help maintenance teams locate the probable affected section.

## Description

The Smart Water Infrastructure Monitoring System is a proposed IoT- and AI/ML-based platform that aims to continuously monitor underground water pipelines. Flow, pressure and vibration sensors placed at selected points collect pipeline-condition readings. An ESP32-based unit is intended to gather and transmit the sensor data to a processing layer. The data-processing and AI/ML components are designed to detect abnormal patterns, estimate the probable affected pipeline section and assign a risk level of Low, Medium or High. The results will be presented through a monitoring dashboard, with early maintenance alerts to help water authorities and maintenance teams investigate possible issues. The project aims to shift pipeline maintenance from a reactive approach to predictive maintenance, reduce avoidable water loss and improve water-supply reliability. The initial prototype is intended for testing in a selected campus water network or controlled pilot zone.

## Key Features

- Monitors important pipeline parameters such as flow, pressure and vibration.
- Supports sensor-data collection through an ESP32-based IoT setup.
- Analyses readings to identify abnormal pipeline behaviour.
- Estimates the probable pipeline section affected by a possible leak.
- Assigns Low, Medium or High risk levels to support maintenance decisions.
- Presents pipeline-monitoring information through a proposed dashboard.
- Generates early maintenance alerts for further investigation.
- Supports testing with real sensor readings and clearly labelled controlled or simulated data when field readings are unavailable.

## Technologies Used

- **Embedded / IoT:** ESP32, flow sensor, pressure sensor and vibration sensor.
- **Programming Language:** Python for data processing and prototype development.
- **AI/ML:** Anomaly detection, probable leak localization and risk prediction; the final model will be selected and validated during development.
- **Database:** SQL / MySQL is proposed for storing sensor readings and monitoring records.
- **Communication:** Wi-Fi-based data transmission from the ESP32.
- **Dashboard:** A monitoring dashboard is planned to display pipeline status and maintenance alerts.

## Tools Used

- **Git and GitHub:** Version control and project repository.
- **Python 3:** Running the included starter data-analysis script.
- **Visual Studio Code or another Python IDE:** Editing and running Python code.
- **ESP32 Serial Monitor:** Checking sensor output during hardware testing.
- **Spreadsheet software:** Viewing and checking sensor-data CSV files.

## Team Members

| Name | Roll Number | Role |
|---|---|---|
| Dharshini V | 7376252AD152 | Team Leader; IoT sensor placement, ESP32 configuration, real-time data collection and pipeline monitoring |
| Srehari B S | 7376252AL224 | IoT sensor placement, ESP32 configuration, real-time data collection and pipeline monitoring |
| Poovendra A | 7376252AD268 | AI/ML anomaly detection, probable leak localization, risk prediction and data processing |
| Logesh G | 7376252AD225 | AI/ML anomaly detection, probable leak localization, risk prediction and data processing |
| Ranjithkumar M | 7376252IT298 | Database management, dashboard development, maintenance alerts, system testing and integration |
| Vignesh S | 7376251CS464 | Database management, dashboard development, maintenance alerts, system testing and integration |


## How to Run

### Current starter prototype

The repository includes `monitor.py` and `sample_sensor_data.csv`. The Python script reads pipeline readings from a CSV file and demonstrates simple threshold-based flags for unusual flow, pressure and vibration values.

**This starter script is only a basic data-processing demonstration. It is not a trained AI/ML model, does not connect to an ESP32 in real time, and does not provide validated leak localization.** The included CSV contains illustrative sample data, not actual field measurements. Thresholds are placeholders and must be calibrated using the selected sensors and the pilot pipeline's normal operating conditions.

### Requirements

- Python 3.10 or later
- No external Python packages are required for this starter script.

### Steps

1. Download or clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repository-name>.git
   ```
2. Open the repository folder:
   ```bash
   cd <your-repository-name>
   ```
3. Run the sample analysis:
   ```bash
   python monitor.py --input sample_sensor_data.csv
   ```

### Using your own sensor dataset

Prepare a CSV file with these exact column headings:

```csv
timestamp,pipeline_section,flow_rate_lpm,pressure_psi,vibration_mm_s,tank_level_percent
```

Then run:

```bash
python monitor.py --input your_sensor_data.csv
```

Use actual sensor readings for a real-data submission. If you use generated or simulated readings, label them clearly as simulated. The ESP32 connection, trained and validated AI/ML model, database, dashboard, and live alert integration are planned development work and are not implemented by this starter script yet.
