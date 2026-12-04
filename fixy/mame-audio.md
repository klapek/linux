# Fix dźwięku i mrożenia wyjścia MAME / SDL na PipeWire (Intel SOF) / MAME & SDL Audio Dropout & Exit Freeze Fix on PipeWire (Intel SOF)

> **Środowisko / Environment:** Linux Mint MATE (X11 / GTK) • Lenovo ThinkPad E16 Gen 2 (Intel MTL / `sofhdadspp`) • PipeWire • MAME 0.264 • `gnome-video-arcade` (Salon gier) • DOSBox / SDL2

---

## 🇵🇱 Polski (PL)

### 1. Objawy problemu
* Podczas gry w MAME (uruchamianym bezpośrednio lub przez frontend `gnome-video-arcade` / *Salon gier*) dźwięk działa poprawnie tylko przez kilkadziesiąt sekund (np. ~77 s), po czym całkowicie milknie.
* Po zaniku dźwięku gra przestaje reagować na klawisz wyjścia (`Esc`) oraz zamknięcie okna — proces `mame` zakleszcza się przy zamykaniu strumienia audio (`sdl_kill: closing audio`) i zamraża interfejs frontendu, wymagając ręcznego ubicia procesu (`pkill -9 mame`).
* W logach systemowych (`journalctl --user -f`) pojawiają się błędy zrywania potoku ALSA/PipeWire na karcie Intel SOF:
  ```text
  pipewire[...]: spa.alsa: hw:sofhdadspp: (294 suppressed) snd_pcm_avail after recover: Przerwany potok
  ```

### 2. Przyczyna
* MAME 0.264 używa domyślnie backendu SDL audio `pulseaudio` (obsługiwanego przez warstwę zgodności `pipewire-pulse`), podczas gdy w samym `mame.ini` parametr `-sound` akceptuje wyłącznie wartości `auto`, `sdl` lub `none`.
* Warstwa zgodności `pipewire-pulse` w połączeniu ze sterownikiem karty dźwiękowej Intel SOF (`hw:sofhdadspp`) i niskim buforem (`audio_latency 2`) doprowadza do niedopełnienia bufora (`EPIPE` / *Przerwany potok*), co blokuje wątek zamykania audio SDL przy wyjściu z emulatora.

### 3. Rozwiązanie

#### Krok 1: Wymuszenie natywnego sterownika `pipewire` i większego bufora w `~/.mame/mame.ini`
Zrób kopię zapasową konfiguracji MAME i zaktualizuj parametry `audiodriver`, `audio_latency` oraz opcjonalnie globalną głośność startową `volume` (w dB, gdzie `-16` to ok. 15% głośności):

```bash
cp ~/.mame/mame.ini ~/.mame/mame.ini.bak

sed -i 's/^audiodriver\b.*/audiodriver               pipewire/' ~/.mame/mame.ini
sed -i 's/^audio_latency\b.*/audio_latency             3/' ~/.mame/mame.ini
sed -i 's/^volume\b.*/volume                    -16/' ~/.mame/mame.ini
```

#### Krok 2: Globalna zmienna `SDL_AUDIODRIVER=pipewire` dla całej sesji (MAME, CPC, DOSBox, aplikacje z menu)
Aby wszystkie emulatory oparte na bibliotece SDL (niezależnie od tego, czy są uruchamiane z terminala, menu pulpitu czy `gnome-video-arcade`) omijały `pipewire-pulse` i korzystały bezpośrednio z PipeWire:

```bash
mkdir -p ~/.config/environment.d
echo 'SDL_AUDIODRIVER=pipewire' > ~/.config/environment.d/sdl-audio.conf

grep -qxF 'export SDL_AUDIODRIVER=pipewire' ~/.profile || echo 'export SDL_AUDIODRIVER=pipewire' >> ~/.profile
```

Załadowanie zmiennej do bieżącej sesji bez konieczności natychmiastowego przelogowania:

```bash
systemctl --user set-environment SDL_AUDIODRIVER=pipewire
```

### 4. Weryfikacja
1. Sprawdź konfigurację w `mame.ini`:
   ```bash
   grep -E "^(audiodriver|audio_latency|volume)\b" ~/.mame/mame.ini
   ```
2. Uruchom MAME w trybie szczegółowym i potwierdź wybór sterownika audio:
   ```bash
   mame -v galaxian | grep -E "Parsing mame.ini|Audio: Driver"
   ```
   Oczekiwany wynik:
   ```text
   Parsing mame.ini
   Audio: Driver is pipewire
   ```
3. Uruchom grę przez `gnome-video-arcade` (*Salon gier*), pograj powyżej 2 minut i wyjdź klawiszem `Esc` — dźwięk działa nieprzerwanie, a powrót do listy gier następuje natychmiast bez zawieszania okna.

---

## 🇬🇧 English (EN)

### 1. Symptoms
* When running games in MAME (either standalone or via the `gnome-video-arcade` frontend), audio works normally for a few dozen seconds (~77 s) and then goes completely silent.
* Once audio drops out, the emulator stops responding to the exit key (`Esc`) and window close events — the `mame` process deadlocks on audio teardown (`sdl_kill: closing audio`) and freezes the frontend UI until forcefully terminated (`pkill -9 mame`).
* System logs (`journalctl --user -f`) show repeated ALSA/PipeWire broken pipe errors on the Intel SOF audio device:
  ```text
  pipewire[...]: spa.alsa: hw:sofhdadspp: (294 suppressed) snd_pcm_avail after recover: Przerwany potok
  ```

### 2. Root Cause
* MAME 0.264 defaults to the SDL `pulseaudio` audio backend (routed through the `pipewire-pulse` compatibility layer), while MAME's own `-sound` option only accepts `auto`, `sdl`, or `none`.
* Using `pipewire-pulse` with the Intel SOF sound hardware (`hw:sofhdadspp`) and a low buffer latency (`audio_latency 2`) triggers buffer underruns (`EPIPE` / Broken pipe), causing SDL's audio shutdown routine to hang upon exiting a game.

### 3. Solution

#### Step 1: Force native `pipewire` SDL driver and increase buffer latency in `~/.mame/mame.ini`
Back up your existing `mame.ini` and update `audiodriver`, `audio_latency`, and optionally global startup `volume` (in dB; `-16` corresponds to roughly 15% volume):

```bash
cp ~/.mame/mame.ini ~/.mame/mame.ini.bak

sed -i 's/^audiodriver\b.*/audiodriver               pipewire/' ~/.mame/mame.ini
sed -i 's/^audio_latency\b.*/audio_latency             3/' ~/.mame/mame.ini
sed -i 's/^volume\b.*/volume                    -16/' ~/.mame/mame.ini
```

#### Step 2: Set `SDL_AUDIODRIVER=pipewire` globally for the desktop session (MAME, CPC, DOSBox, GUI launchers)
Ensure all SDL-based emulators (launched from terminal, desktop menus, or `gnome-video-arcade`) bypass `pipewire-pulse` and connect directly to native PipeWire:

```bash
mkdir -p ~/.config/environment.d
echo 'SDL_AUDIODRIVER=pipewire' > ~/.config/environment.d/sdl-audio.conf

grep -qxF 'export SDL_AUDIODRIVER=pipewire' ~/.profile || echo 'export SDL_AUDIODRIVER=pipewire' >> ~/.profile
```

Apply the variable to the active user manager session without logging out immediately:

```bash
systemctl --user set-environment SDL_AUDIODRIVER=pipewire
```

### 4. Verification
1. Verify updated values in `mame.ini`:
   ```bash
   grep -E "^(audiodriver|audio_latency|volume)\b" ~/.mame/mame.ini
   ```
2. Run MAME with verbose logging and confirm the active audio driver:
   ```bash
   mame -v galaxian | grep -E "Parsing mame.ini|Audio: Driver"
   ```
   Expected output:
   ```text
   Parsing mame.ini
   Audio: Driver is pipewire
   ```
3. Launch a game via `gnome-video-arcade`, play for more than 2 minutes, and press `Esc` — audio remains stable and MAME exits cleanly back to the game list without freezing.