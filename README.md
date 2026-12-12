# Minimalist 14 — Wear OS 6 watch face

A minimalist black watch-face starter for OnePlus Watch 4, targeting Wear OS 6 and Watch Face Format (WFF) 4.

## Status

This is a **starter project, not a finished installable watch face**. The project structure and a preliminary WFF layout are included. The rolling 14-day calendar and final visual polish remain to be implemented and validated with Android Studio's WFF validator.

## Design brief

- Black background; large white 24-hour time; smaller seconds.
- 14 consecutive dates in two rows of seven; current date highlighted blue.
- White step and battery indicators.
- No decorative rings.
- AOD: time and current date number inside a blue circle only.

## Target device

OnePlus Watch 4: round 1.5-inch (about 38.1 mm) LTPO OLED, 466 × 466 px. The 40 mm figure is an approximate rounded description, not the manufacturer's stated diagonal.

Official specifications: https://www.oneplus.com/global/oneplus-watch-4/specs

## Build and validation

Open this folder in Android Studio with Wear OS support. Validate the WFF XML before building or installing. No APK has been built or tested yet.

## Remaining work

- Implement rolling date arithmetic (month/year boundaries and leap years).
- Implement the blue current-date highlight.
- Finish white step/battery icon layout.
- Validate ambient behavior and test on the physical watch.

References:
- https://developer.android.com/training/wearables/wff
- https://developer.android.com/training/wearables/wff/setup
- https://developer.android.com/training/wearables/wff/ambient
