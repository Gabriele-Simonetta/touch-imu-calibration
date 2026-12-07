# Companion – calibrazione touch / IMU

Test di calibrazione dei gesti touch (AXS5106L) e dei gesti di movimento (IMU QMI8658) per il progetto **Companion** su Waveshare ESP32-C6-Touch-LCD-1.47.

Data test: **2026-12-07**

## Hardware

| Componente | Dettaglio |
|---|---|
| Scheda | Waveshare ESP32-C6-Touch-LCD-1.47 |
| Display | ST7789, 320×172 (landscape) |
| Touch | AXS5106L, I2C (SDA 18, SCL 19), RST 20, INT 21 |
| IMU | QMI8658, I2C 0x6B (stesso bus del touch) |

## Arduino IDE

- Board: ESP32C6 Dev Module
- **USB CDC On Boot → Enabled** (altrimenti la Serial non esce)
- Serial Monitor a 115200 baud

## Struttura

```
test/      sketch di calibrazione (.ino)
results/   risultati misurati e soglie scelte
patch/     fix da portare nel firmware principale (ISR touch)
```

## Esito in breve

- Il problema dei **tap non rilevati** dall'AXS5106L si risolve con un **ISR sul pin INT (FALLING)** più `bsp_touch_read(true)` quando l'interrupt è scattato o un gesto è in corso → vedi [`patch/touch_isr.md`](patch/touch_isr.md).
- Le soglie di touch e IMU ricavate dalle misure sono in [`results/RESULTS.md`](results/RESULTS.md).
