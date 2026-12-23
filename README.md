# hair_pin

Una molletta per capelli con sopra una piccola me in pixel art. Cammina quando cammino, protesta se la tocco troppo e ogni tanto tira fuori un cartello.

![Bianca in pixel art: saluta, cammina, beve il caffè, finisce a testa in giù e balla](media/bianca.webp)

È fatta di tre cose: un ESP32-C6 con display touch e batteria, una scocca stampata in 3D e un'app Android che le parla via Bluetooth.

## Cosa fa

Sta in piedi e ogni 12-45 secondi si inventa qualcosa da fare. L'IMU le dice cosa sto facendo io:

- se cammino o corro, cammina o corre anche lei;
- se la scuoto, la inclino o la capovolgo, se ne accorge e la prende come può;
- se le arriva un colpo, si spaventa.

Il touch è il suo punto debole. Un tocco e risponde, tre e si imbroncia, cinque e si imbroncia il doppio. Se tieni il dito sullo schermo sono coccole. Dalle 23 alle 7 tende ad addormentarsi.

I cartelli dicono cose come "CAFFÈ", "Dov'è Ryuk?" o "OVER-THINKING". Alcune frasi hanno il loro orario: "FAME" esce a pranzo e a cena. Con lo stesso cartello mostra anche la batteria, le notifiche del telefono e il codice per l'abbinamento.

## L'app

![Tre schermate dell'app: la home con Bianca, il cartello con scritto "Dov'è Ryuk?" e la lista delle animazioni](media/app.webp)

Dall'app le faccio fare un'animazione, le scrivo il cartello (o un gruppo di massimo 8 frasi), regolo la luminosità, controllo la batteria, la mando a dormire e scelgo quali notifiche inoltrarle. L'anteprima del cartello va a capo come il firmware, pixel per pixel.

Le schermate qui sopra vengono dall'app aperta nel browser, senza molletta collegata. Quella vera è Android, e il Bluetooth vuole Android 13 o successivo. Come si compila e si abbina è scritto in [app/README.md](app/README.md).

```bash
cd app
pnpm install --frozen-lockfile
pnpm android
```

## La scocca

![La scocca esplosa che gira: guscio e coperchio viola, stellina e cuore rosa](media/scocca.webp)

Guscio, coperchio con l'incavo per incollare la molletta, una stellina a perno e un cuore da appendere. Gli STL sono in [`scocca/stl`](scocca/stl), il sorgente OpenSCAD è [`scocca/scocca.scad`](scocca/scocca.scad).

Le misure segnate `DA MISURARE` nel sorgente sono stime. Prima di stampare passaci col calibro.

## Hardware

- [Waveshare ESP32-C6-Touch-LCD-1.69](https://www.waveshare.com/wiki/ESP32-C6-Touch-LCD-1.69): display ST7789 240x280, usato in orizzontale
- batteria LiPo 803040
- una molletta a scatto e un po' di colla

## Firmware

Serve [PlatformIO](https://platformio.org/). Il firmware e le animazioni si caricano separatamente, perché gli sprite in `data/` vanno su LittleFS:

```bash
pio run -t upload     # firmware
pio run -t uploadfs   # animazioni
```

La logica che non dipende dall'hardware si testa sul PC:

```bash
pio test -e native -e native-player -e native-battery -e native-cadence
```

I test dell'app sono `pnpm test`, dentro `app/`.

## Dove sta cosa

| Cartella | Contenuto |
| --- | --- |
| `src/` | firmware |
| `data/` | animazioni nel formato che legge la molletta |
| `sprites/` | i PNG originali |
| `tools/` | conversione degli sprite, font e raster del cartello, icona dell'app |
| `app/` | app Android (Expo) |
| `scocca/` | la scocca |
| `test/` | test del firmware |
