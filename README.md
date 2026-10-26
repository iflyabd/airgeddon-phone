# airgeddon-phone

[airgeddon](https://github.com/v1s1t0r1sh3r3/airgeddon) 12.01, patched to run
the **complete** toolkit from an Android phone (Parrot Security aarch64 chroot)
with **two USB Wi-Fi adapters at the same time**.

Built and verified on a OnePlus 11R (SM8475), kernel
`5.10.236-android12-OP-WILD`, with:

| | Adapter | Driver | Bands | Role |
|---|---|---|---|---|
| wifi1 | MT7601U (`148f:7601`) | `mt7601u` | 2.4 GHz | fake AP, unicast management TX, injection |
| wifi2 | D-Link DWA-185 / RTL8812BU (`0bda:b812`) | `rtl88x2bu` | 2.4 + 5 GHz | AP on both bands, monitor, broadcast deauth |

The radio drivers, firmware, udev rules and the `usbwlan`/`usbbt`/`cellwan`
commands live in the companion repo
[`android-usb-radio-toolkit`](https://github.com/iflyabd/android-usb-radio-toolkit).

## Documentation

* **[USAGE.md](USAGE.md)** — complete step-by-step guide, including the
  three password-capture paths (PMKID, handshake, captive portal).

## Related repos

* **[wifi-tools-phone-patches](https://github.com/iflyabd/wifi-tools-phone-patches)**
  — wifite, wifiphisher, fluxion, fern, kismet, wash, reaver, bully,
  hcxdumptool, bettercap, mdk4 patched for the same two radios.
* **[android-usb-radio-toolkit](https://github.com/iflyabd/android-usb-radio-toolkit)**
  — drivers, firmware, `usbwlan`, tray icons, boot layer.

## The one hardware rule

The `rtl88x2bu` driver **drops unicast management TX**. Broadcast is fine.

That means:

* Auth DoS, client-targeted deauth and mdk4 client deauth must be sent by the
  **MT7601U**.
* The DWA-185 can run a fake AP on 2.4 and 5 GHz and can broadcast deauth.
* The DWA-185 cannot be a Wi-Fi **client** at all — association needs a unicast
  auth frame that never leaves the driver.

The patches below detect this automatically and swap roles, so you can start
any attack from either adapter without thinking about it.

## Install

```sh
# 1. drivers + hardware commands (see that repo for details)
git clone https://github.com/iflyabd/android-usb-radio-toolkit.git
cd android-usb-radio-toolkit && sudo ./install.sh --verify

# 2. airgeddon itself
git clone https://github.com/iflyabd/airgeddon-phone.git
cd airgeddon-phone
sudo cp -a airgeddon.sh language_strings.sh known_pins.db plugins imgs .airgeddonrc \
     /usr/share/airgeddon/
sudo install -m 755 custom/bin/* /usr/local/bin/
```

Dependencies beyond a normal airgeddon install: `hostapd`, `dhcpd`, `nft`,
`bettercap`, `beef`, `lighttpd`, `dnsmasq`, `ettercap`, `mdk4`,
`python3-gi` + GTK3 for the tray.

## Launcher

```sh
airgeddon-phone twin2      # 2.4 GHz dual-radio Evil Twin
airgeddon-phone twin5      # 5 GHz (single 5 GHz radio)
airgeddon-phone capture    # capture-oriented session
airgeddon-phone monitor [ch]  # ready monitor iface + tool list
airgeddon-phone tools      # tool menu
airgeddon-phone setup      # dry run: capability matrix, nothing launched
```

The launcher:

1. loads both driver stacks in the safe order
   `cfg80211 → mac80211 → mt7601u → 88x2bu`;
2. regenerates `/usr/local/bin/airmon-ng` if missing or old;
3. leaves both adapters **managed** (airgeddon refuses an interface that is
   already in monitor mode);
4. starts the per-adapter tray icons if needed;
5. prints the role matrix and starts airgeddon.

Run it on the chroot display, e.g. `DISPLAY=:1`.

## Why the patches

`custom/patches/airgeddon-phone.patch` is the full diff against stock 12.01.
Every hunk carries an `airgeddon-phone-patch` comment.

| Function | Change |
|---|---|
| `prepare_et_monitor` | use the secondary radio's own interface as the monitor; never create a VIF on the radio that injects (a VIF on the DWA phy kills injection) |
| `restore_et_interface` | never delete the secondary radio's own interface; restore it to managed + `ip link up` + `nmcli managed yes`; remove the static neighbour entry pinned for bettercap |
| `iface_driver_name`, `iface_is_dwa185`, `find_iface_by_driver` | driver-based detection via `ethtool -i`, never name-based |
| `switch_to_mt7601u_for_unicast_dos` | if the selected adapter is the DWA-185, run unicast-mgmt attacks (mdk4 Auth DoS, client deauth) on the MT7601U instead, with a one-line notice |
| `et_authdos_role_swap` | inside Evil Twin with Auth DoS: DWA runs the fake AP, MT7601U sends the Auth DoS frames |
| `select_secondary_interface` | strip the `@parent` suffix Android prints for stacked interfaces (`rmnet_data2@rmnet_ipa0`) |
| `launch_dos_pursuit_mode_attack` | correct deauth source interface when the secondary radio is also the deauth radio |
| `launch_bettercap_sniffing` | bettercap's `http.proxy` needs `-gateway-override` **plus** a pinned `ip neigh` entry for the AP address |
| `capture_handshake_evil_twin` | capture on the primary interface, send all three deauth variants from the secondary radio when one is present |

`airmon-ng` is a deterministic shim: `start` switches the same interface in
place and prints `monitor mode enabled on <if>`, `stop` prints
`(mac80211 station mode vif enabled on [phy]<if>)`. Stock airmon-ng takes the
vendor-driver branch for this Realtek phy and prints a name airgeddon parses
wrongly (`enabled`, or the channel number).

## Verified feature matrix

Every row was run on the live display with the real radios.

| Feature | Radios | Result |
|---|---|---|
| Evil Twin 5 (just AP) | MT AP + DWA deauth | `AP-ENABLED`, 2,324 DeAuth frames/10 s on air |
| Evil Twin 6 (ettercap) | DWA AP | full run, clean teardown |
| Evil Twin 7 (bettercap + sslstrip2) | DWA AP | proxy `192.169.1.1:8080` answers 200 through `curl -x` |
| Evil Twin 8 (BeEF) | DWA AP | hook injected into proxied HTML, 303 modules |
| Evil Twin 9 (captive portal) | DWA AP | hostapd, dnsmasq, lighttpd, password validation |
| DoS 5 (mdk4 deauth amok) | DWA/MT | 10,296 frames; deauth AP→client 2,927 and client→AP 2,920 |
| DoS 7 (Auth DoS) | auto-swap to MT | 99,830 packets, 30,784 auth frames captured on air |
| ET Auth DoS | DWA AP + MT attacker | 17,860 sent, 36,030 auth frames captured, hostapd survived |

Notes on the proofs:

* `aireplay-ng --test` and `mdk4 d` packet counters are **not** injection
  tests. The first only counts probe responses, the second sends nothing until
  it sees client traffic. Use `usbwlan verify-tx`.
* `mdk4 d` needs a live client and deauths it in both directions; that was
  proven with our own AP + client pair. The client only survived because the
  injector shared its phy — a test-rig limit, not an attack limit.
* 5 GHz is proven by interface state and `AP-ENABLED` on ch36; there is no
  5 GHz AP in range here to test injection against.

## Using it

### Dual-radio Evil Twin (2.4 GHz)

```
airgeddon-phone twin2
  -> select interface (usbwlan1 = MT7601U)
  -> 2 monitor mode
  -> 7 Evil Twin
  -> 5 just AP  (or 6 ettercap / 7 bettercap / 8 BeEF / 9 captive portal)
  -> target AP
  -> deauth method 2 (Aireplay)
  -> DoS pursuit mode: y
  -> secondary interface: autoselect  (picks usbwlan0 = DWA-185)
  -> internet interface: rmnet_data1
```

The summary screen shows `Secondary interface: usbwlan0`.

### Auth DoS (role swap)

Pick the DWA-185 as the interface, then Auth DoS. Airgeddon prints:

```
[i] Auth DoS: usbwlan0 runs the fake AP, usbwlan1 sends the Auth DoS frames.
```

Standalone DoS menu does the same:

```
[i] Unicast management TX needed: using usbwlan1 instead of usbwlan0 for this attack.
```

### Stopping cleanly

* Press **Enter in the airgeddon window** when it says "Press [Enter] to stop".
* Exit the main menu with `0`, then `0`, and answer **n** to
  "preserve monitor mode" (otherwise the adapter is left in monitor and the
  panel icon stays broken).
* Or from a shell: `usbwlan managed --wifi1` / `--wifi2`.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| "Interface enabled selected. Mode: (Non wifi adapter)" | the `airmon-ng` shim is missing/old; `airgeddon-phone setup` regenerates it |
| Evil Twin deauth does nothing | a monitor VIF was created on the injecting radio; the patch prevents it, verify you run the patched `airgeddon.sh` |
| `mdk4 d` sends 0 packets | no client traffic on the target; that is normal until a station talks |
| DWA cannot connect to an AP | expected, unicast mgmt TX is dropped; use the MT7601U as client |
| bettercap proxy will not start | missing `-gateway-override` or the `ip neigh` pin (both patched) |
| ettercap dies loading gconv | `/usr/lib/aarch64-linux-gnu/gconv`: dirs 755, files 644 |
| BeEF returns 404 from `127.0.0.1` | that is BeEF's subnet guard; the hooking subnet is `192.169.1.0/24` |
| `iptables` filter table errors | Android owns it (`xt_quota2`); never flush it |
| Adapter gone after a replug | `usbwlan heal-wifi1` / `heal-wifi2`, or wait for `usbwlan watch` |
| nmcli shows both adapters `unavailable` | NM supplicant died; `usbwlan managed --wifi1` restarts it |

More: [`android-usb-radio-toolkit` troubleshooting](https://github.com/iflyabd/android-usb-radio-toolkit/blob/main/docs/TROUBLESHOOTING.md).

## Repo layout

```
airgeddon.sh              patched airgeddon 12.01
language_strings.sh       upstream
known_pins.db             upstream
plugins/ imgs/            upstream
.airgeddonrc              upstream config
UPSTREAM-README.md        upstream README
custom/bin/airgeddon-phone   launcher
custom/bin/airmon-ng         deterministic shim
custom/bin/usbwlan           dual-adapter manager
custom/bin/usbwlan-tray      per-adapter tray icon + chooser
custom/patches/              full diff against stock airgeddon.sh
```

## Re-applying after an upstream update

```sh
cd /usr/share/airgeddon
patch -p1 < /path/to/custom/patches/airgeddon-phone.patch
bash -n airgeddon.sh
```

The patch expects stock 12.01. If upstream changed the touched functions, apply
the hunks by hand — each one is marked with `airgeddon-phone-patch`.

## License

airgeddon is GPL-2.0; see `LICENSE`. The patches and helper scripts in
`custom/` are released under the same license.
