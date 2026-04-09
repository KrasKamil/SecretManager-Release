# Secret Manager 🔐

![Flutter](https://img.shields.io/badge/Flutter-%2302569B.svg?style=for-the-badge&logo=Flutter&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Security](https://img.shields.io/badge/Security-HMAC--SHA256-red?style=for-the-badge)

**Secret Manager** to innowacyjna aplikacja na system Android, która łączy w sobie generator haseł kryptograficznych oraz "Cyfrowy Testament" (Dead Man's Switch), a wszystko to ukryte za interfejsem w pełni działającego, niepozornego kalkulatora.

Ze względów bezpieczeństwa (ochrona algorytmów i wektorów ataku), kod źródłowy tego projektu znajduje się w prywatnym repozytorium. Ta strona służy jako wizytówka projektu oraz miejsce dystrybucji gotowej aplikacji.

---

## 📥 Pobierz aplikację

Gotowy plik instalacyjny `.apk` (wersja Release) znajdziesz w zakładce **[Releases](../../releases)** po prawej stronie.
*Aplikacja działa na systemie Android (zoptymalizowana m.in. pod nakładki Xiaomi/HyperOS).*

---

## ✨ Główne Funkcje

### 🧮 1. Niewidzialny Kamuflaż (Fake Calculator)
Po uruchomieniu aplikacji użytkownik widzi standardowy, działający kalkulator. Nie ma tu ekranu logowania ani podejrzanych przycisków. 
* **Ukryte wejście:** Aby dostać się do Skarbca, należy wykonać specyficzną sekwencję (np. trzykrotne kliknięcie w ukryty obszar), a następnie autoryzować się za pomocą systemowej **Biometrii** (odcisk palca / skan twarzy).

### 🔑 2. Bezszyfrowy Portfel Haseł
Aplikacja **nie przechowuje Twoich haseł** ani w bazie danych, ani w chmurze. 
* Używa algorytmu **HMAC-SHA256**. 
* Podajesz tylko jedno *Hasło Główne* (Master Password) oraz nazwę serwisu (np. "gmail"). 
* Aplikacja matematycznie w locie wylicza unikalne, bardzo silne hasło. Bez Twojego Hasła Głównego (które masz tylko w głowie), nikt – nawet po kradzieży telefonu – nie odzyska Twoich danych.

### 💀 3. Cyfrowy Testament (Dead Man's Switch)
Zabezpieczenie na wypadek nieprzewidzianych zdarzeń. 
* Możesz zapisać tajną wiadomość (np. dostęp do portfela krypto lub list do bliskich) w sprzętowym, szyfrowanym module telefonu (`FlutterSecureStorage`).
* Ustawiasz czas swojej "nieobecności" (np. 30 dni). 
* Każde wejście do Skarbca resetuje ten licznik. Jeśli nie zalogujesz się przez wyznaczony czas, kalkulator automatycznie ujawni ukrytą wiadomość dla osoby, która odblokuje Twój telefon.
* Aplikacja posiada zaawansowany system powiadomień w tle (`flutter_local_notifications`), który ostrzeże Cię, gdy Twój czas będzie dobiegał końca, dając Ci szansę na reset zegara.

---

## 🛠️ Technologie i Bezpieczeństwo

* **Framework:** Flutter / Dart
* **Autoryzacja:** Zabezpieczenia biometryczne (Local Auth).
* **Storage:** Wbudowany, sprzętowy Keystore Androida (`flutter_secure_storage`).
* **Czas:** Weryfikacja czasu rzeczywistego przez serwery **NTP** (odporność na ręczne cofanie zegara w ustawieniach telefonu).
* **Izolaty:** Obsługa powiadomień i cykli życiowych w asynchronicznych procesach w tle (izolaty Darta), z uwzględnieniem restrykcyjnych polityk zarządzania baterią (np. MIUI/HyperOS).

---

## 📸 Zrzuty ekranu

Ze względu na zaimplementowane mechanizmy bezpieczeństwa (`FLAG_SECURE`), system Android blokuje możliwość wykonywania zrzutów ekranu oraz nagrywania wewnątrz Skarbca. Poniżej prezentujemy jedynie "publiczną" część aplikacji.

<p align="center">
  <img src="link_do_zdjecia_kalkulatora.png" width="250" alt="Widok kalkulatora">
  
  <img src="link_do_grafiki_zablokowane.png" width="250" alt="Widok skarbca zablokowany">
</p>

> *"Prywatność oznacza, że nikt – nawet Ty sam w trybie debugowania – nie może podejrzeć Twoich sekretów."*

---

*Zbudowane z dbałością o prywatność. Nikt oprócz Ciebie nie ma dostępu do Twoich tajemnic.*
