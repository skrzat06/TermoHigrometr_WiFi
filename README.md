# TermoHigrometr_WiFi
Wemos D1 mini | DHT22 shield | ESPHome | HomeAssistant | Temperatura | Wilgotność


# 📁 Projekt: Termometr i Higrometr Wi-Fi (Wemos D1 Mini + DHT22)

Ten projekt wykorzystuje płytkę **Wemos D1 Mini** z dedykowanym shieldem **DHT22** pod kontrolą oprogramowania **ESPHome**. Urządzenie integruje się natywnie z **Home Assistant** poprzez API, zapewniając precyzyjne odczyty temperatury i wilgotności.

## 🛠 Specyfikacja techniczna
* **Kontroler:** Wemos D1 Mini (ESP8266)
* **Czujnik:** DHT22 (Shield)
* **Komunikacja:** Wi-Fi (API ESPHome)
* **Pinologia:** Dane z czujnika przesyłane są przez pin **D4 (GPIO2)** – typowy dla shieldów Wemos.

## 🚀 Funkcje
* **Natywne API:** Automatyczne wykrywanie w Home Assistant bez brokera MQTT.
* **Web Server (v3):** Podgląd danych na żywo przez przeglądarkę pod adresem IP urządzenia.
* **Statystyki:** Dzięki `state_class: measurement` dane są zapisywane w statystykach długoterminowych HA (wykresy roczne).
* **Precyzja:** Odczyty z dokładnością do 0,1 jednostki.

## 📝 Instrukcja instalacji

1.  **Przygotowanie:** Podłącz Wemos D1 Mini do komputera/RPi przez USB.
2.  **Kompilacja:** Skopiuj powyższy kod YAML do swojego panelu ESPHome w Home Assistant.
3.  **Wdrożenie:** * Kliknij **Install**.
    * Wybierz **Manual download** (jeśli instalujesz pierwszy raz przez przeglądarkę) lub **Plug into this computer**.
    * Po pierwszym wgraniu kablowym, kolejne aktualizacje będą odbywać się bezprzewodowo (**OTA**).
4.  **Integracja:** Home Assistant automatycznie powiadomi o znalezieniu nowego urządzenia w sekcji *Ustawienia -> Urządzenia oraz usługi*.

## ⚠️ Uwagi eksploatacyjne
* **Ciepło procesora:** Shieldy DHT22 zamontowane bezpośrednio na Wemosie mogą zawyżać temperaturę o ok. 1-2°C z powodu ciepła generowanego przez ESP8266. W razie potrzeby dodaj filtr `offset` w konfiguracji.
* **Zasilanie:** Urządzenie wymaga stabilnego zasilania 5V przez port microUSB.
