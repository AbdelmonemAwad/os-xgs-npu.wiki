# Installing

Two roads. Most people want a firewall: build the image, which has everything inside. Those who want
to read, build and change the drivers take the files. Both end in the same place - OPNsense with an
**XGS** section in its menu - and every page there is photographed, in English and in Arabic, in
[The pages](The-pages).

> [!IMPORTANT]
> **Your appliance, your decision.** Nothing here carries a warranty of any kind. Try a release on an
> appliance you can reach before you trust it with a network you depend on, and keep a serial cable
> at hand: an XGS has no screen, so its serial console is the only way in until the network is up.

> [!IMPORTANT]
> **Vendor version 21 or 22 as the appliance's last vendor install is best**: the most stable with this
> project. The coprocessor keeps the software its last vendor install put there, and installing
> OPNsense leaves it as it is; the drivers know what vendor versions 21, 22 and 23 leave. **Vendor
> versions 19 and 20's are not supported yet** - support for both is coming
> ([#1303](https://github.com/AbdelmonemAwad/os-xgs-npu/issues/1303)) - so an appliance whose last vendor
> install was one of them takes vendor version 21 or 22 once before the image
> ([which vendor version it ran last](https://github.com/AbdelmonemAwad/os-xgs-npu/blob/main/docs/guide/step-by-step.md#which-vendor-version-it-ran-last)).

## The image, step by step

### 1. Build it

![The image builder's page](https://raw.githubusercontent.com/AbdelmonemAwad/os-xgs-npu/main/docs/images/screens/en/20-builder-page.png)

Open **[the build page](https://build.npuforge.org/)**. It builds an image
from the official OPNsense image - fetched from OPNsense's own mirror and its checksum verified -
with this project's newest release, its plugins, the Arabic translation and the right-to-left layout
already inside. Nothing is installed on your computer, and no part of OPNsense lives in the builder's
repository.

![The image builder's form](https://raw.githubusercontent.com/AbdelmonemAwad/os-xgs-npu/main/docs/images/screens/en/21-builder-form.png)

Choose, from the top:

| choice | for an XGS |
|---|---|
| **OPNsense release** | the release the drivers are built against - 26.7 today |
| **Image type** | **serial**: the appliance has no screen |
| **Serial console speed** | the speed your terminal is set to. OPNsense's default is 115200; the vendor's firmware uses 38400 on the same port. Choose wrong and the appliance boots into a console you cannot read |
| **Where the console goes** | **Serial port only** |
| **Front panel** | leave the panel on for an XGS 3300; **No front panel** for an appliance without one, like the XGS 136 |
| **Driver** | `latest`, the project's newest release, unless you know why not |

Then **Build it**: GitHub opens in a new tab with the request filled in - press **Submit new issue**
there and come back. That one press is what authenticates you, and the reason no token is needed. The
page reads the request back, follows the build, and gives you the download. **Fork and build in my
account** does the whole thing in your own account instead, with a token you give it.

The builder's own page, with why it works this way:
[xgs-image-builder](https://github.com/AbdelmonemAwad/xgs-image-builder).

### 2. Write it and install

Write the image to a USB stick, connect the serial console at the speed you chose (8N1), and boot the
appliance from the stick. It is OPNsense's own installer from here: log in as `installer` and install
to the appliance's disk.

**On an XGS 87 the disk is its eMMC.** FreeBSD 15.1's own driver does not bring that card up, so an image
built from os-xgs-npu 0.2.0-alpha.1.1 or later carries fchemmc, the plugin's own driver for it, and the
installer offers the card as `mmcsd0`. On 2026-11-23 killahop installed onto it - ZFS, stripe, `mmcsd0`
alone - on killahop's own XGS 87, which started from it and took a kernel update with the system on it,
and by killahop's report of 2026-12-14 has run from it since, through OPNsense updates up to 26.7.10p2
([the readings](https://github.com/AbdelmonemAwad/os-xgs-npu/blob/main/docs/measurements/xgs87-killahop/README.md)).
A card that FreeBSD's own driver touched last - after a boot of a system without fchemmc - answers
nothing until its power is removed: if the installer offers no `mmcsd0`, power the appliance off, not a
restart, and boot the stick again. There is no XGS 87 in the lab; this is that one appliance's record.

### 3. The first boot assigns the ports

At the first boot from the disk, the console counts thirty seconds down and then assigns the front
ports by the names on the chassis - any key during the countdown leaves it to you instead:

| | XGS 3300 | XGS 136 |
|---|---|---|
| **WAN** | Port2 | Port1 |
| **LAN** | every other front port, in one bridge, on **192.168.1.1/24** with DHCP | the same |
| **MGMT** | the management port, on **192.168.100.1/24** with DHCP | none - the XGS 136 has no management port |

A box whose ports were set up by hand is never touched.

### 4. Log in

Plug a computer into a LAN port - or the XGS 3300's management port - and open
**https://192.168.1.1** (or **https://192.168.100.1**). OPNsense's own login opens; change the
password it ships with first.

![Lobby: Dashboard on an XGS 3300](https://raw.githubusercontent.com/AbdelmonemAwad/os-xgs-npu/main/docs/images/screens/en/00-lobby-dashboard.png)

The dashboard has the appliance drawn on it, its fans and temperatures, and - from the widget list -
the connections in hardware.

### 5. The XGS section

![XGS: Overview on an XGS 3300](https://raw.githubusercontent.com/AbdelmonemAwad/os-xgs-npu/main/docs/images/screens/en/01-xgs-overview.png)

Everything the project adds is in **XGS**, between Interfaces and Firewall: **Overview**, **Settings**,
**Ports**, **Transceivers**, **IPsec**, **Offloaded Flows**, **Updates**, **Problem Reports** and the
log. Hardware offloading and the flow maker are switched on in **Settings**. Each page, and the four
plugins' pages, are shown and explained in [The pages](The-pages).

### 6. In Arabic

![XGS: Overview on an XGS 3300, in Arabic](https://raw.githubusercontent.com/AbdelmonemAwad/os-xgs-npu/main/docs/images/screens/ar/01-xgs-overview.png)

The image carries the Arabic translation of the whole interface and its right-to-left layout:
**System > Settings > General > Language**, then **العربية (Arabic)**.

### 7. Updates

![XGS: Updates on an XGS 3300](https://raw.githubusercontent.com/AbdelmonemAwad/os-xgs-npu/main/docs/images/screens/en/07-xgs-updates.png)

OPNsense's own firmware page does not list this project; **XGS > Updates** does. **Check for
updates** asks GitHub for the newest release, **Update** installs it, and the new driver loads at the
next boot - nothing reboots on its own. The appliance photographed here was updated by hand from the
development branch, which the page says; one installed from the image follows the releases.

**Tested:** an image built this way installed on an XGS 3300 on 2026-10-16 and assigned its own front
ports at its first boot. On the XGS 136 the image has not been booted yet; it was installed the
second way, below.

## For experts: the files, directly

For those who want to work on the drivers: FreeBSD kernel modules for an undocumented coprocessor,
written from the outside. A mistake in one can stop an appliance until it is power-cycled by hand, so
this road asks for a serial console, an appliance you can reach, the source read before it is loaded,
and a way to reinstall. On an appliance already running OPNsense:

```sh
git clone https://github.com/AbdelmonemAwad/os-xgs-npu
cd os-xgs-npu
./install/install.sh
```

One installer reads the board's assembly number and installs only that board's pieces; any other
board gets nothing. The driver is built on the appliance against the running kernel's own sources,
and stamped with it. Before blaming the driver for a network with no internet, check that the
firewall resolves a name - the repository's
[installing guide](https://github.com/AbdelmonemAwad/os-xgs-npu/blob/main/docs/guide/installing.md)
says why, and everything else about the boot hooks, the pages and updating.
