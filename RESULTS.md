# Risultati calibrazione – 2026-12-07

Valori misurati come media ± deviazione standard; per ciascuno è indicata la soglia scelta per il firmware.

## Touch (AXS5106L)

| Gesto | Misurato | Costante | Valore |
|---|---|---|---|
| Tap – durata | 60 ± 61 ms | `TAP_MAX_MS` | 300 ms |
| Doppio tap – pausa tra i tap | 216 ± 27 ms | `DTAP_GAP` | (misurato) |
| Doppio tap – finestra | – | `DTAP_WINDOW_MS` | 546 ms |
| Swipe – spostamento orizzontale | 285 ± 5 px | `SWIPE_MIN_PX` | 139 px |
| Hold – durata | – | `HOLD_TIME_MS` | 1228 ms |
| Hold – pausa max tra campioni | – | `HOLD_MAX_GAP` | 400 ms |
| Hold – raggio max di movimento | – | `HOLD_RADIUS` | 20 px |

## IMU (QMI8658)

| Gesto | Misurato (g) | Costante | Valore |
|---|---|---|---|
| Tilt avanti / indietro (asse X) | avanti 0.212 ± 0.065 · indietro 0.926 ± 0.083 | `TILT_X_THR` | 0.07 g |
| Tilt sinistra / destra (asse Y) | sinistra 0.784 ± 0.106 · destra 0.880 ± 0.170 | `TILT_Y_THR` | 0.34 g |
| Shake – escursione max | 3.857 ± 0.202 | `SHAKE_THR` | 1.46 g |
| Conferma gesto | – | `IMU_CONFIRM_MS` | 1000 ms |

## Blocco da incollare nel firmware

```cpp
// Touch
constexpr uint32_t TAP_MAX_MS     = 300;
constexpr uint32_t DTAP_WINDOW_MS = 546;
constexpr int16_t  SWIPE_MIN_PX   = 139;
constexpr uint32_t HOLD_TIME_MS   = 1228;
constexpr uint32_t HOLD_MAX_GAP   = 400;
constexpr int16_t  HOLD_RADIUS    = 20;

// IMU
constexpr float    TILT_X_THR     = 0.07f;
constexpr float    TILT_Y_THR     = 0.34f;
constexpr float    SHAKE_THR      = 1.46f;
constexpr uint32_t IMU_CONFIRM_MS = 1000;
```

## Note

- Il tilt in avanti (0.212 g) è molto più debole di quello indietro (0.926 g): la soglia X a 0.07 g è bassa, quindi conviene verificare che non scatti per vibrazioni appoggiando il dispositivo.
- Nel firmware attuale `imu.h` usa `IMU_CONFIRM_MS = 800`; il valore calibrato è 1000.
