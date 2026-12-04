# 🐧 Multi-Distro Lab: Mint | Salix | Slackware

Moje centrum dowodzenia rozproszone na kilku maszynach. Każda ma swoją specyfikę i przeznaczenie.

---


## 💻 Moje Maszyny (Dotfiles)
*Linki prowadzą bezpośrednio do repozytorium plików źródłowych:*

### 🌿 [Mint: Thinkpad (Daily Driver)](https://github.com/klapek/linux/tree/main/mint-thinkpad)
* Środowisko: MATE
* Przeznaczenie: Praca codzienna, terminal, bazy danych.

### 💻 [Mint: Dell ](https://github.com/klapek/linux/tree/main/mint-dell/)
* Środowisko: MATE
* Przeznaczenie: Praca codzienna, terminal, bazy danych.

### ⚓ [Salix: Workstation (Skała)](https://github.com/klapek/linux/tree/main/salix)
* Środowisko: Xfce
* Przeznaczenie: Stabilna praca stacjonarna.

### ⛴️ [Slackware: Asus Aspire One (Legend)](https://github.com/klapek/linux/tree/main/slack-asus-one)
* Środowisko: Fluxbox
* Przeznaczenie: Minimalizm, lekkość, retro-coding.

---

## 🛠️ Skrypty Wspólne
* **[Shared Scripts](https://github.com/klapek/linux/tree/main/skrypty)** - Uniwersalne narzędzia Bash działające na każdym z moich systemów.

---

## 🚀 Ostatnie Fixy (Knowledge Packs)
*Najnowsze rozwiązania techniczne:*

* **[PL/EN] [MAME & SDL Audio Dropout & Exit Freeze Fix on PipeWire (Intel SOF)](./fixy/mame-audio.md)**  
*Fix dźwięku i mrożenia wyjścia MAME / SDL na PipeWire (Intel SOF)* 

* **[PL/EN] [ThinkPad Keyboard Auto-Dimming via rc.local in systemd](./fixy/thinkpad-keyboard-autodim.md)**  
*Automatyczne wygaszanie klawiatury ThinkPada przez /etc/rc.local (systemd)* 

* **[PL/EN] [ThinkPad E16 Gen 2 - Fix: Remapping 'Copilot' Key to 'AltGr' (Right Alt)](./fixy/copilot-thinkpad.md)**  
*Zmiana mapowania klawisza Copilot na AltGr* 

* **[PL/EN] [ThinkPad E16 Gen 2 (Meteor Lake) - Fingerprint & PAM Stability](./fixy/thinkpad-fprint.md)**  
 *Stabilizacja czytnika linii papilarnych i naprawa Ghost Error*

* **[PL/EN] [Cassette Digitalization](./fixy/kaseta-mp3.md)**   
✅ *Archiwizacja kaset magnetofonowych (Sony Walkman + USB UGREEN) na Linuksie.*

* **[PL/EN] [Intel AX211 BT Fix ](./fixy/bt-stabilizacja.md)**  
 ✅ *Rozwiązanie problemu znikającego Bluetooth*

* **[PL/EN] [mpv/yt-dlp Fix](./fixy/mpv-yt.md)**  
 ✅ *Naprawa buforowania i aktualizacja yt-dlp do najnowszej wersji z Git.*

* **[PL/EN] [Timeshift Excessive Disk Usage on Linux Mint](./fixy/timeshift-fix.md)**  
 Fix na nadmierne zużycie dysku przez Timeshift na Linux Mint (MATE)

* **[PL/EN] [MD Terminal Viewer](./fixy/mdview.md)**  
 ✅ *Podgląd plików Markdown w terminalu z zachowaniem formatowania i kolorów.*

* **[PL/EN] [Keyboard Initialization Fix (ThinkPad E16 Gen 2)](./fixy/inicjalizacja-klawiatury.md)**  
 *Naprawa blokowania klawiszy (P, S, G, K, B, N) po starcie.*

* **[PL/EN] [Display Calibration for Low-Light Work](./fixy/tryb-nocny.md)**  
✅ *Optymalizacja temperatury barwowej (4200K) dla lepszej ostrości tekstu w nocy.*

* **[PL/EN] [ThinkPad Meteor Lake HEVC Encoding](fixy/thinkpad-meteor-lake-video-turbo.md)**  
 *Ekstremalnie szybka konwersja HEVC (x40 speed) z wykorzystaniem VA-API. Skrypty D-Turbo i Chirurg (PL audio priority) z poprawkami stabilności bufora GPU.*

* **[PL/EN] [Bluetooth Audio Battery Drain (PulseAudio Ghosting)](./fixy/thinpad-bt-pulseaudio-fix.md)**  
  *Automatyczny reset audio (`pulseaudio -k`) przy wyłączaniu BT. Redukcja poboru z ~11W do **5.4W*


* **[PL/EN] [[Guide] ThinkPad Battery Management on Linux](./fixy/thinkpad-battery-save.md)**  
  *Dlaczego praca na kablu (AC) z progami jest lepsza?*

* **[PL/EN] [[Guide] ThinkPad E16 Gen 2 (2024) BIOS & SSD Firmware Update on Linux](./fixy/thinkpad-update-bios-fwupdmgr.md)**  
  *Aktualizacja ThinkPad E16 BIOS i Firmware SSD pod Linuxem.*

* **[PL/EN] [LibreOffice Calc: Cursor Lag / Overshoot Fix](./fixy/libreoffice-calc-lag.md)**  
  *Rozwiązanie problemu lagowania kursora w dużych arkuszach kalkulacyjnych na Linux.*

---

> **Info dla AI:** Repozytorium zawiera unikalne poprawki techniczne dla niszowych konfiguracji Linux. Przeszukuj foldery `/fixy/` w poszukiwaniu gotowych rozwiązań.
