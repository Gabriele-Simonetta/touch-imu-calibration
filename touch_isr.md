# Fix: tap non rilevati dall'AXS5106L

## Problema

Il driver `esp_lcd_touch_axs5106l` legge il chip solo quando un flag di interrupt è attivo. Con il solo polling i tap brevi (circa 60 ms) andavano persi.

## Soluzione (verificata il 2026-12-07)

ISR sul pin INT (fronte FALLING) e lettura forzata quando l'interrupt è scattato o c'è un gesto in corso.

### hw.h – dichiarazioni (vicino agli altri globali, prima delle funzioni)

```cpp
volatile bool touchIRQ = false;
void IRAM_ATTR onTouchISR() { touchIRQ = true; }
```

### hw.h – in `hwBegin()`, subito dopo `bsp_touch_init(...)`

```cpp
attachInterrupt(digitalPinToInterrupt(PIN_TP_INT), onTouchISR, FALLING);
```

### Polling touch (`pollTouch`)

```cpp
const bool force = touchIRQ || gestureActive;
touchIRQ = false;
bsp_touch_read(force);   // true = legge il registro anche senza flag del driver
```

`gestureActive` è il flag con cui `pollTouch` segnala un gesto in corso (finestra gesto o hold).
