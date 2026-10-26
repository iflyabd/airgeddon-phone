# airgeddon-phone

Patched [airgeddon](https://github.com/v1s1t0r1sh3r3/airgeddon) for running the
full toolkit from an **Android phone** (Parrot Security aarch64 chroot) with two
USB Wi-Fi adapters at the same time:

| | Adapter | Driver | Bands | Notes |
|---|---|---|---|---|
| wifi1 | MT7601U | `mt7601u` | 2.4 GHz | can inject, can do unicast management TX |
| wifi2 | DWA-185 | `rtl88x2bu` | 2.4 + 5 GHz | broadcast TX only for management frames |

Everything here was validated on a OnePlus 11R (SM8475) running a custom 5.10
kernel with both drivers built in.

## The one hardware rule

The `rtl88x2bu` driver **drops unicast management TX** (broadcast works fine).
Consequences:

* Auth DoS, directed deauth and mdk4 client deauth must be sent by the MT7601U.
* The DWA-185 can run a fake AP on 2.4 and 5 GHz, and can broadcast deauth.
* The DWA-185 cannot act as a Wi-Fi *client* at all (association needs a
  unicast auth frame).

The patches below make airgeddon detect this and swap roles automatically, so
you can start any attack from either adapter.

## What is patched (`custom/patches/airgeddon-phone.patch`)

* `prepare_et_monitor` / `restore_et_interface` — never create a monitor VIF on
  the radio that is injecting (a VIF on the DWA phy kills injection), use the
  secondary radio's own interface, restore it to managed on exit, and remove the
  static neighbour entry pinned for bettercap.
* `iface_driver_name`, `iface_is_dwa185`, `find_iface_by_driver` — driver-based
  interface detection (`ethtool -i`), never name-based.
* `switch_to_mt7601u_for_unicast_dos` — when the selected adapter is the
  DWA-185, automatically run unicast-mgmt attacks (mdk4 Auth DoS, client deauth)
  on the MT7601U instead.
* `et_authdos_role_swap` — inside Evil Twin with Auth DoS, the DWA runs the fake
  AP and the MT7601U sends the Auth DoS frames.
* `select_secondary_interface` — strips the `@parent` suffix that Android's
  `ip link` prints for stacked interfaces (`rmnet_data2@rmnet_ipa0`).
* `launch_dos_pursuit_mode_attack` — correct deauth source interface when the
  secondary radio is also the deauth radio.
* `launch_bettercap_sniffing` — bettercap's `http.proxy` needs
  `-gateway-override` plus a static `ip neigh` entry for the AP address.
* `capture_handshake_evil_twin` — capture on the primary interface but send all
  three deauth variants from the secondary radio when one is present.

## Verified feature matrix

| Feature | Result |
|---|---|
| Evil Twin 5 (just AP) | AP-ENABLED + 2,324 deauth frames/10 s on air |
| Evil Twin 6 (ettercap) | full run, clean teardown |
| Evil Twin 7 (bettercap + sslstrip) | proxy 192.169.1.1:8080 answers 200 |
| Evil Twin 8 (BeEF) | hook injected, 303 modules |
| Evil Twin 9 (captive portal) | portal, DHCP, password validation |
| DoS 5 (mdk4 deauth amok) | 10,296 frames; deauth sent AP→client and client→AP |
| DoS 7 (Auth DoS) | auto-switch to MT, 30,784 auth frames on air |
| ET Auth DoS | DWA AP + MT attacker, 36,030 auth frames, hostapd survives |

## Contents

```
airgeddon.sh              patched airgeddon (12.01)
language_strings.sh       upstream
known_pins.db             upstream
plugins/ imgs/            upstream
.airgeddonrc              upstream config
UPSTREAM-README.md        upstream README
custom/bin/airgeddon-phone   launcher (capture | setup | monitor | tools | twin2 | twin5)
custom/bin/airmon-ng         deterministic airmon-ng shim (start/stop in place)
custom/bin/usbwlan           dual-adapter manager (managed/monitor/verify-tx/...)
custom/bin/usbwlan-tray      per-adapter tray icon + Wi-Fi chooser
custom/patches/           the diff against stock airgeddon.sh
```

## Install

```sh
# airgeddon itself
sudo cp -a airgeddon.sh language_strings.sh known_pins.db plugins imgs .airgeddonrc \
     /usr/share/airgeddon/

# helper scripts
sudo install -m 755 custom/bin/* /usr/local/bin/
```

`airgeddon-phone` regenerates the `airmon-ng` shim if it is missing, loads both
driver stacks in the safe order (`cfg80211 → mac80211 → mt7601u → 88x2bu`),
sets both adapters to monitor mode and launches airgeddon.

```sh
airgeddon-phone twin2    # 2.4 GHz dual-radio Evil Twin
airgeddon-phone twin5    # 5 GHz (single 5 GHz radio)
airgeddon-phone capture  # capture-oriented session
airgeddon-phone setup    # dry run, prints the capability matrix
```

`usbwlan verify-tx [wifi1|wifi2] [ch] [secs]` is the injection test that
actually works on this hardware. Do **not** use `aireplay-ng --test` or
`mdk4 d` packet counters for that purpose: the first only counts probe
responses, the second sends nothing until it sees client traffic.

## Notes

* Android's `iptables` filter table cannot be edited (`xt_quota2` rules), so the
  phone image uses a narrow `iptables-legacy` wrapper; it is not part of this
  repository.
* ettercap needs world-readable gconv modules
  (`/usr/lib/aarch64-linux-gnu/gconv`: dirs 755, files 644) because it drops to
  uid 65534.
* BeEF needs `/usr/local/bin/beef` pointing at `/usr/share/beef-xss/beef`.

## License

airgeddon is GPL-2.0; see `LICENSE`. The patches and helper scripts in
`custom/` are released under the same license.
