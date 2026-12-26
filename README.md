# Analysis of two-finger scrolling touchpad gesture failure on a Framework Laptop 13

Investigate the reason why the touchpad's two-finger scrolling gesture failed to work on a Framework Laptop 13 running KDE desktop environment.

<https://gitlab.com/brlin/fw13-touchpad-two-finger-scrolling-gesture-failure-analysis>  
[![The GitLab CI pipeline status badge of the project's `main` branch](https://gitlab.com/brlin/fw13-touchpad-two-finger-scrolling-gesture-failure-analysis/badges/main/pipeline.svg?ignore_skipped=true "Click here to check out the comprehensive status of the GitLab CI pipelines")](https://gitlab.com/brlin/fw13-touchpad-two-finger-scrolling-gesture-failure-analysis/-/pipelines) [![GitHub Actions workflow status badge](https://github.com/brlin-tw/fw13-touchpad-two-finger-scrolling-gesture-failure-analysis/actions/workflows/check-potential-problems.yml/badge.svg "GitHub Actions workflow status")](https://github.com/brlin-tw/fw13-touchpad-two-finger-scrolling-gesture-failure-analysis/actions/workflows/check-potential-problems.yml) [![pre-commit enabled badge](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white "This project uses pre-commit to check potential problems")](https://pre-commit.com/) [![REUSE Specification compliance badge](https://api.reuse.software/badge/gitlab.com/brlin/fw13-touchpad-two-finger-scrolling-gesture-failure-analysis "This project complies to the REUSE specification to decrease software licensing costs")](https://api.reuse.software/info/gitlab.com/brlin/fw13-touchpad-two-finger-scrolling-gesture-failure-analysis)

\#touchpad \#kde-plasma \#gesture \#analysis

## Environment

- **Hardware:** Framework Laptop 13 (AMD Ryzen 7040 Series / `FRANMDCP07`), BIOS `03.20`
- **Touchpad:** `PIXA3854:00 093A:0274 Touchpad` (`/dev/input/event7`, `i2c-PIXA3854:00`, `i2c_hid_acpi` + `hid-multitouch`)
- **OS:** Ubuntu 26.04.1 LTS (Resolute Raccoon), kernel `7.0.0-1007-vmware`
- **Desktop / Input Stack:** KDE Plasma Wayland (`kwin-wayland` `4:6.6.7-0ubuntu0.1`, `libinput10` `1.31.1-1ubuntu1.2`)

## Symptoms

- Two-finger scrolling stopped working across both native Wayland applications (e.g. Dolphin) and XWayland applications (e.g. Firefox, `xev`), occurring after an `s2idle` suspend/resume cycle.
- Swiping with two fingers moved the pointer instead of scrolling.
- Configuration and KWin state appeared normal:
    + `~/.config/kcminputrc` had `Enabled=true` and `ScrollMethod=1` under `[Libinput][2362][628][PIXA3854:00 093A:0274 Touchpad]`.
    + KWin D-Bus (`org.kde.KWin` `/org/kde/KWin/InputDevice/event7`) reported `enabled: true`, `scrollTwoFinger: true`, `scrollEdge: false`, `scrollFactor: 1`, and `gestureSupport: true`.

## Investigation & Evidence

1. **Kernel & Driver Check**
   + `/proc/bus/input/devices` and sysfs confirmed `i2c-PIXA3854:00` (`0018:093A:0274.0004`) remained bound to `i2c_hid_acpi` and `hid-multitouch` with multitouch capabilities (`ABS_MT_*`, `BTN_TOOL_DOUBLETAP`).
2. **`libinput` Verification (`libinput-debug-events.out.txt`)**
   + Running `sudo libinput debug-events --device /dev/input/event7` produced `POINTER_SCROLL_FINGER` events (`vert` deltas with `(finger)` source), proving that the touchpad hardware, kernel drivers, and `libinput` (`1.31.1`) were all functioning properly.
3. **Client Event Verification (`xev.out.txt`)**
   + Running `xev` during a two-finger scroll gesture showed only `MotionNotify` events and zero `ButtonPress`/`ButtonRelease` (buttons 4/5) scroll events.
   + This confirmed that `kwin_wayland`'s own `libinput` session was desynced and dispatching two-finger swipes as pointer motion instead of scroll events.
4. **D-Bus Property Toggle**
   + Toggling `scrollTwoFinger` (`false` -> `true`) on `/org/kde/KWin/InputDevice/event7` via `qdbus6` did not restore scrolling.

## Resolution

Unbinding and rebinding the touchpad's I2C-HID device forced `kwin_wayland` to tear down and recreate its `libinput` device handle, immediately restoring two-finger scrolling without needing to log out or reboot:

```bash
echo "i2c-PIXA3854:00" | sudo tee /sys/bus/i2c/drivers/i2c_hid_acpi/unbind
sleep 1
echo "i2c-PIXA3854:00" | sudo tee /sys/bus/i2c/drivers/i2c_hid_acpi/bind
```

## Artifacts

- [libinput-debug-events.out.txt](libinput-debug-events.out.txt) — `libinput debug-events` capture showing `POINTER_SCROLL_FINGER` events on `event7`
- [xev.out.txt](xev.out.txt) — `xev` capture showing `MotionNotify` without scroll button events

## Licensing

Unless otherwise noted([comment headers](https://reuse.software/spec-3.3/#comment-headers)/[REUSE.toml](https://reuse.software/spec-3.3/#reusetoml)), this product is licensed under [the 4.0 International version of the Creative Commons Attributions-SharedAlike license](https://creativecommons.org/licenses/by-sa/4.0/), or any of its more recent versions of your preference.

This work complies to [the REUSE Specification](https://reuse.software/spec/), refer to the [REUSE - Make licensing easy for everyone](https://reuse.software/) website for info regarding the licensing of this product.
