# esp32-freeRTOS-daq
A deterministic multi-task data acquisition pipeline on ESP32 using **FreeRTOS** (via ESP-IDF v5).   Samples an ADC channel at 100 Hz, runs sliding-window Z-score anomaly detection, and streams telemetry to an MQTT broker over WiFi — with a software watchdog for 99.9% uptime.
