<div align="center">

# ESP8266 DHT Sensor

**Mały termometr i higrometr z Wi-Fi: odczyty na stronie WWW i na wyświetlaczu LCD.**

[🇬🇧 English](README.md) · 🇵🇱 Polski

[![CI](https://github.com/pi0trdotsys/ESP8266-DHT-Sensor/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/ESP8266-DHT-Sensor/actions/workflows/ci.yml)
![ESP8266](https://img.shields.io/badge/ESP8266-NodeMCU-E7352C?logo=espressif&logoColor=white)
[![Licencja](https://img.shields.io/github/license/pi0trdotsys/ESP8266-DHT-Sensor)](LICENSE)

[Zgłoś problem](https://github.com/pi0trdotsys/ESP8266-DHT-Sensor/issues)

</div>

Płytka ESP8266 odczytuje temperaturę i wilgotność z czujnika DHT11 albo DHT22. Sprawdzisz je w telefonie lub komputerze, bo płytka ma własną stronę WWW, albo na wyświetlaczu obok. To dobry pierwszy projekt z Wi-Fi: kilka tanich części, płytka stykowa i jeden szkic.

## Zdjęcia

| Strona WWW | Urządzenie na płytce stykowej |
|:---:|:---:|
| <img src="img/page.png" width="380" alt="Strona z tytułem ESP8266 DHT Server, temperatura 22.20 °C i wilgotność 64.00 %"> | <img src="img/bare_project.jpg" width="425" alt="Płytka NodeMCU, niebieski czujnik DHT11 i świecąca zielona dioda na płytce stykowej, podłączone do niebieskiego wyświetlacza LCD 20x4, który pokazuje godzinę, 22.20 °C i 64.00 %"> |
| Działa w przeglądarce na każdym urządzeniu w Twojej sieci | Wyświetlacz pokazuje też dzień i godzinę |

## Funkcje

- **Strona z odczytami:** temperatura i wilgotność w przeglądarce, odświeżane co 10 sekund bez przeładowania strony.
- **Wyświetlacz LCD 20x4:** te same odczyty na samym urządzeniu, a do tego godzina i dzień tygodnia po polsku.
- **Zegar z internetu:** czas pochodzi z serwera NTP, więc niczego nie trzeba ustawiać.
- **Dioda stanu:** świeci po poprawnym odczycie, gaśnie, gdy czujnik nie odpowiada.
- **Samo wraca do sieci:** gdy Wi-Fi zniknie, płytka łączy się ponownie.
- **DHT11 albo DHT22:** czujnik wybierasz, zmieniając jedną linię szkicu.

## Jak zacząć

### Co jest potrzebne

- płytka z ESP8266, na przykład NodeMCU
- czujnik DHT11 albo DHT22
- wyświetlacz LCD HD44780, 20x4, z adapterem I2C (szkic używa wszystkich czterech linii, więc wyświetlacz 16x2 wymaga zmian w kodzie)
- dioda LED z rezystorem 220 Ω
- rezystor 4,7 kΩ do linii danych czujnika
- płytka stykowa i przewody

### Połączenia

| Element | Pin ESP8266 |
|---|---|
| czujnik DHT, dane | D3 (GPIO0), przez rezystor 4,7 kΩ |
| LCD, SDA | D2 (GPIO4) |
| LCD, SCL | D1 (GPIO5) |
| dioda LED, dłuższa nóżka | D4 (GPIO2), przez rezystor 220 Ω |
| zasilanie czujnika i LCD | 3V3 |
| masa wszystkich części | GND |

Szkic szuka wyświetlacza pod adresem I2C 0x27. Pełny schemat jest w pliku `esp8266-dht.sch` (EAGLE), a rysunek pinów ESP8266 w katalogu [`pinout/`](pinout/ESP8266-Pinout-Datasheet-Features-Applications.png).

### Wgranie programu

1. Pobierz kod:

   ```bash
   git clone https://github.com/pi0trdotsys/ESP8266-DHT-Sensor.git
   ```

2. Zainstaluj Arduino IDE z [obsługą płytek ESP8266](https://github.com/esp8266/Arduino#installing-with-boards-manager) i te biblioteki:
   - z menedżera bibliotek: Adafruit Unified Sensor, DHT sensor library, LiquidCrystal I2C i NTPClient
   - z GitHuba: [ESPAsyncTCP](https://github.com/me-no-dev/ESPAsyncTCP) i [ESPAsyncWebServer](https://github.com/me-no-dev/ESPAsyncWebServer)
3. Obok `esp8266-dht/esp8266-dht.ino` utwórz plik `passwords.h` z danymi swojej sieci Wi-Fi. Git pomija ten plik, więc hasło nie trafi do repozytorium.

   ```cpp
   const char* ssid = "twoja-siec";
   const char* password = "twoje-haslo";
   ```

4. Szkic jest ustawiony na DHT11. Jeśli masz DHT22, odkomentuj linię `#define DHTTYPE DHT22` i zakomentuj tę z `DHT11`.
5. Wybierz swoją płytkę (dla NodeMCU: „NodeMCU 1.0 (ESP-12E Module)”) i wgraj szkic.
6. Otwórz Monitor portu szeregowego z prędkością 115200, odczytaj adres IP płytki i wpisz go w przeglądarce w tej samej sieci Wi-Fi.

Jeśli czujnik nie daje odczytów, wgraj `dht22_test/dht22_test.ino`. To krótki test, który co 2 sekundy wypisuje odczyty z DHT22 w Monitorze portu szeregowego, bez Wi-Fi i wyświetlacza.

## Adresy strony

Płytka podaje też każdy odczyt jako zwykły tekst, więc możesz go użyć we własnym skrypcie.

| Adres | Co zwraca |
|---|---|
| `/` | strona z oboma odczytami |
| `/temperature` | temperatura w °C, na przykład `22.20` |
| `/humidity` | wilgotność względna w %, na przykład `64.00` |

## Prywatność

Odczyty zostają w Twojej sieci domowej i nigdzie nie są zapisywane. Strona nie ma hasła, więc otworzy ją każdy, kto korzysta z tego samego Wi-Fi. Z tego samego powodu nie udostępniaj jej w całym internecie. Płytka pobiera czas z `pool.ntp.org`, a przeglądarka wczytuje dwie ikony na stronie z serwisu Font Awesome.

## Technologie

- ESP8266 ze środowiskiem Arduino (C++)
- ESPAsyncWebServer i ESPAsyncTCP, DHT i Adafruit Unified Sensor, LiquidCrystal I2C, NTPClient
- HTML, CSS i JavaScript wysyłane prosto z pamięci płytki
- EAGLE do schematu

## Dla deweloperów

| Ścieżka | Co zawiera |
|---|---|
| `esp8266-dht/` | główny szkic ze stroną WWW |
| `dht22_test/` | test czujnika |
| `esp8266-dht.sch` | schemat |
| `esp8266-dht.brd` | szkic płytki drukowanej: elementy są rozmieszczone, ale nie ma jeszcze ścieżek |
| `i2c_adapter.scr` | niedokończony skrypt EAGLE dla elementu z adapterem LCD |
| `pinout/` | piny ESP8266 |

Przy każdym pull requeście GitHub Actions kompiluje oba szkice dla płytki NodeMCU.

## Status projektu

Stabilny, zmienia się rzadko. Znane ograniczenia:

- Zegar zawsze używa czasu UTC+2, więc w Polsce pokazuje dobrą godzinę latem, a zimą spieszy się o godzinę. Żeby to zmienić, popraw `utcOffsetInSeconds` w szkicu.
- Bez Wi-Fi płytka ciągle próbuje się połączyć i nie robi pomiarów.
- Wyświetlacz nie jest czyszczony między odczytami, więc na końcu linii może zostać znak po dłuższym tekście.

## Licencja

MIT, zobacz [LICENSE](LICENSE).
