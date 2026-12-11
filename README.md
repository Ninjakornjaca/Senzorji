# 📡 iPhone MQTT Hub

Spletna aplikacija (PWA) za pošiljanje podatkov senzorjev z iPhona ter lastnih MQTT sporočil prek šifrirane TLS/SSL povezave.

- **Spletna aplikacija:** https://ninjakornjaca.github.io/Senzorji/

## 🔒 Nastavitve MQTT strežnika (Node-RED)

| Parameter | Vrednost | Opomba |
| :--- | :--- | :--- |
| **Server** | `broker.emqx.io` | Javni EMQX MQTT posrednik |
| **Port (Node-RED)** | `8883` | Šifriran MQTTS (v Node-RED obkljukaj **Use TLS**) |
| **Port (iPhone Web)** | `8084` | Šifriran WebSocket SSL (`wss://broker.emqx.io:8084/mqtt`) |

## 📋 Seznam MQTT topicov in struktura JSON podatkov

| Senzor / Funkcija | MQTT Topic | Primer JSON paketa (`msg.payload`) |
| :--- | :--- | :--- |
| **Pospeškomer (z gravitacijo)** | `iphone/senzor/accelerometer` | `{"x": 0.12, "y": -0.45, "z": 9.81, "ts": 1733950200000}` |
| **Linearni pospešek (brez gravitacije)** | `iphone/senzor/linear_acceleration` | `{"x": 0.01, "y": -0.02, "z": 0.00, "ts": 1733950200000}` |
| **Giroskop** | `iphone/senzor/giroskop` | `{"alpha": 1.2, "beta": -0.4, "gamma": 0.1, "ts": 1733950200000}` |
| **Orientacija / Kompas** | `iphone/senzor/orientacija` | `{"alpha": 184.5, "beta": 12.1, "gamma": -1.4, "heading": 175.5, "ts": 1733950200000}` |
| **GPS Lokacija** | `iphone/senzor/gps` | `{"lat": 45.8451, "lon": 14.6912, "speed": 0, "alt": 440.5, "acc": 5.0, "ts": 1733950200000}` |
| **Baterija** | `iphone/senzor/baterija` | `{"level": 84, "charging": false, "ts": 1733950200000}` |
| **Ročni payload / ukazi** | `iphone/message` | Poljuben JSON, številka ali besedilo |
| **Vsi topici hkrati (wildcard)** | `iphone/#` | Sprejme vse zgoraj naštete topice v eno vozlišče |
