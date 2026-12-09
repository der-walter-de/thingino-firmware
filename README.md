# Walter Monitor camera firmware

This is the camera firmware behind **[Walter Monitor](https://monitor.der-walter.de)**: infrared Wi-Fi cameras that watch for rats, mice and other activity in the dark and report every detection to one web portal.

It is a fork of [Thingino](https://github.com/themactep/thingino-firmware), the open-source firmware for Ingenic SoC IP cameras. We build it for one camera only, the Sonoff CAM-B1P, and change as little as possible. Everything else comes from Thingino unchanged.

## What Walter Monitor does

- **Non-toxic rodent monitoring.** The camera shows whether, where and when rodents are active, with picture and time, without walking the bait stations. That tells you whether bait is needed at all and whether a measure worked.
- **Detection on our server, not in the camera.** The camera only sends short still-image events. An AI detector sorts them into animal, person and vehicle, so a moving shadow does not raise an alarm.
- **One portal for all sites.** Sites, floor plans with camera positions, open events, measures and a PDF report that supports HACCP documentation.
- **Data stays in Germany.** No facial recognition.

Pest controllers invite their customers to exactly the site they are responsible for. More at [monitor.der-walter.de](https://monitor.der-walter.de).

## What this fork changes

The goal: a non-technical customer sets up the camera with a phone in a few minutes, with no app and no account at the camera vendor.

| Change | Status |
|---|---|
| Build workflow for the CAM-B1P only ([walter-b1p.yml](.github/workflows/walter-b1p.yml)) | done |
| Setup Wi-Fi named `Walter-Monitor-xxxx` (last MAC digits) instead of `THINGINO-xxxx` | done, untested on hardware |
| Setup page in Walter Monitor design: pick the Wi-Fi from a list, enter the password, done. The Wi-Fi key is derived in the browser, so no password crosses the open setup network in clear text | done, untested on hardware |
| Back to the setup Wi-Fi if the camera cannot join a new network within 3 minutes (wrong password); meant for upstream | done, untested on hardware |
| Setup Wi-Fi stays open for 30 instead of 10 minutes | done |
| Mosquitto 2.0.23 re-release hash, cherry-picked from upstream `ciao` | done |
| Sensor IQ file from the original Sonoff firmware (`sc2337p-t23.bin`, as for the Sonoff S3W): much clearer night image than the generic SC2336 file, same exposure | done, tested on the CAM-B1P |
| prudynt setting `image.ae_it_max`: cap the longest exposure (sensor lines) so moving animals at night are not smeared | tested on the CAM-B1P (T23): the SDK call returns success, but the limit stays at the sensor default, so no effect; not sent upstream |
| Voice prompts in German | planned |

The Wi-Fi password is entered on the camera's own setup page. It never reaches our servers.

Our agent that talks to the portal is not part of this firmware. It lives on the microSD card, so we can update it without reflashing.

## Setup for customers

1. Create the camera in the Walter Monitor portal and download the ZIP.
2. Unzip it onto an empty microSD card (FAT32, 4–32 GB).
3. Insert the card, power the camera, wait for two beeps. Installing takes 5–10 minutes.
4. Join the `Walter-Monitor-…` Wi-Fi with your phone, choose your network and enter its password.

## Building

The [walter-b1p](.github/workflows/walter-b1p.yml) workflow builds the firmware on every push to `master` and keeps the image with its SHA-256 for 90 days. Locally, as with Thingino:

```
git clone --recurse-submodules https://github.com/der-walter-de/thingino-firmware
cd thingino-firmware
BOARD=sonoff_b1p_t23n_sc2336_atbm6012bx make fast
```

## Branches

- `master`: Walter Monitor. Thingino `ciao` at [7d4a2a1](https://github.com/themactep/thingino-firmware/commit/7d4a2a1f13d4dad590e2ec5e7f206aeee06db12e) plus our commits.
- `upstream-master` and the other branches: unchanged mirrors of Thingino.

## License and credits

All credit for the firmware goes to the [Thingino project](https://github.com/themactep/thingino-firmware) and its contributors. Thingino's own scripts are under the [MIT License](LICENSE). Linux, BusyBox and other components keep their own licenses (mostly GPL); their sources come from the pinned Buildroot submodule. The original Thingino README is kept as [README.thingino.md](README.thingino.md).

Walter Monitor is not affiliated with Thingino or with Sonoff. Sonoff and CAM-B1P are trademarks of their owners and are named here only to say which hardware this firmware runs on.
