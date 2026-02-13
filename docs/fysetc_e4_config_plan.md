# FYSETC E4 Configuration Plan

## Status: In Progress

## Board: FYSETC E4 v1.0 (ESP32, 4x onboard TMC2209)
## Pinmap: FYSETC_E4

## Known Hardware
- **Motors:** 1.8 degree (200 steps/rev)
- **Worm gear ratio:** 144:1
- **Belt reduction:** Yes, ratio TBD (need pulley tooth counts)
- **Microstepping:** 16x for tracking

## Steps Per Degree Calculation
```
STEPS_PER_DEGREE = (200 * 16 * 144 * belt_ratio) / 360
```
- Without belt: (200 * 16 * 144) / 360 = 1280
- With 2:1 belt: 2560
- With 3:1 belt: 3840
- With 4:1 belt: 5120
- **Waiting on user for actual belt pulley tooth counts to finalize**

## Config.h Settings (confirmed)
```c
#define PINMAP                       FYSETC_E4
#define AXIS1_DRIVER_MODEL           TMC2209
#define AXIS2_DRIVER_MODEL           TMC2209
#define AXIS1_DRIVER_MICROSTEPS           16
#define AXIS2_DRIVER_MICROSTEPS           16
#define AXIS1_DRIVER_MICROSTEPS_GOTO       4   // optional, for faster slews
#define AXIS2_DRIVER_MICROSTEPS_GOTO       4
#define MOUNT_TYPE                       GEM   // confirm with user
```

## Still TODO
- [ ] Get belt reduction ratio (pulley tooth counts)
- [ ] Calculate final STEPS_PER_DEGREE
- [ ] Set AXIS1_DRIVER_IRUN / IGOTO (need motor rated current)
- [ ] Set AXIS2_DRIVER_IRUN / IGOTO
- [ ] Confirm mount type (GEM vs FORK vs ALTAZM)
- [ ] Decide on AXIS1_REVERSE / AXIS2_REVERSE (test after first power-on)
- [ ] Optional: WiFi setup (SERIAL_RADIO)
- [ ] Optional: Rotator on Axis 3 (Z driver)
- [ ] Optional: Focuser on Axis 4 (E0 driver)
- [ ] Optional: Dew heaters on HEAT_E0 / HEAT_BED outputs
- [ ] Optional: Home switches on X_MIN / Y_MIN
