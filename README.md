# VitaSense – AI & IoT-Based Health Screening System

### Early Screening of Anemia and Malnutrition in Children and Pregnant Women

## About the Project

VitaSense is an AI and IoT-based healthcare screening prototype designed to support the early identification of potential anemia and malnutrition risks among children and pregnant women.

The system combines physiological signal monitoring, nutritional measurements, and digital screening to support preliminary health assessments, particularly in underserved and rural communities.

## Key Features

- **Nutrition Screening:** Uses age, height, weight, MUAC (where applicable), and swelling information for preliminary nutritional assessment.
- **Anemia Screening:** Supports screening using measured hemoglobin values and applicable reference thresholds.
- **IoT Integration:** Uses ESP32 and MAX30102 to collect and display physiological signals.
- **Environmental Monitoring:** Integrates DHT22 for ambient temperature and humidity readings.
- **Signal Analysis:** Captures and stores experimental red and infrared waveform data for research.
- **Digital Records:** Maintains screening records locally on the mobile application.

## Technology Stack

- **Frontend:** React Native, Expo
- **Backend:** Python, FastAPI
- **Hardware:** ESP32, MAX30102, DHT22
- **Machine Learning:** Python, Scikit-learn
- **Development Tools:** GitHub, Google Colab

## System Architecture

Mobile Application → ESP32 → Sensor Data Collection → Signal Processing → Screening and Data Visualization

## Project Status

Prototype development is in progress. Mobile application development and preliminary signal-processing experiments have been implemented. Hardware integration, testing, and Android deployment remain ongoing.

## Important Medical Disclaimer

VitaSense is an experimental screening-support prototype and is not a medical diagnostic device. MAX30102 readings are not used to determine hemoglobin levels. Anemia screening relies on actual measured hemoglobin values. Clinical assessment by qualified healthcare professionals is required.

## Future Enhancements

- Complete hardware integration and validation.
- Improve experimental signal-processing models.
- Enhance mobile application functionality.
- Conduct controlled testing and evaluation.
- Develop a deployable Android application.
