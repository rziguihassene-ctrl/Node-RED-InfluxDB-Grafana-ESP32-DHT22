# Node-RED-InfluxDB-Grafana-ESP32-DHT22

Guide complet pour créer un dashboard IoT avec le stack MING (MQTT · InfluxDB · Node-RED · Grafana).

## 📋 Description

Système de monitoring en temps réel de température et humidité utilisant :
- **ESP32** + capteur DHT22
- **Node-RED** comme broker MQTT et pont vers InfluxDB
- **InfluxDB Cloud** pour le stockage des données
- **Grafana Cloud** pour la visualisation

## 🚀 Installation Rapide

### 1. Télécharger les fichiers

Clonez ce repository ou téléchargez les fichiers suivants :
- `esp32_dht22_mqtt.ino` - Code Arduino pour l'ESP32
- `nodered_flow.json` - Flow Node-RED complet

### 2. Configurer l'ESP32

1. Ouvrez `esp32_dht22_mqtt.ino` dans Arduino IDE
2. Modifiez les paramètres de connexion :
```cpp
