---
title: "Fixing Xbox Series X|S Controller with the Official Dongle on Arch Linux (Omarchy)"
date: 2025-12-18
publish: true
draft: false
tags: ["linux", "games"]
categories: ["blog"]
summary: "The official Xbox wireless dongle isn't plug-and-play on Linux. It needs firmware uploaded at runtime by a user-space daemon called xow, and one USB pairing first."
---

![xboxcontroller](/images/xboxcontroller.png)

I just wanted to play God of War on Steam. I plugged the official Microsoft dongle into my Arch PC, turned on the controller, and watched the LED blink. And blink. A few minutes later I accepted that plug-and-play wasn't going to happen.

Bluetooth works out of the box on Linux. The dongle doesn't. It speaks Microsoft's own wireless protocol, and it needs firmware loaded every time it starts. On Linux, that job falls to a small program called `xow`.

## My setup

Arch Linux (Omarchy) with Hyprland, playing through Steam. The controller is an Xbox Wireless Controller (Series X|S, USB-C, Carbon Black), and the dongle is the Microsoft Xbox Wireless Adapter, which shows up in `lsusb` as `045e:02fe`.

## What went wrong

The dongle showed up in `lsusb`, so Linux could see it. It just wouldn't pair. I Googled the blinking LED, then worked through it with AI, and that's how I landed on `xow` as the workaround.

Installing `xow` didn't fix it straight away. The service kept crashing and restarting, and the logs had errors like `Failed to load firmware`, `Firmware reset timed out` and `LIBUSB_ERROR_ACCESS`. The worst part: sometimes `systemctl status` said the service was active, and the controller still did nothing.

## Why it happens

`xow` isn't a kernel driver. It runs as a normal program, talks to the dongle over USB through `libusb`, uploads Microsoft's firmware when it starts, and then pretends to be a regular controller so games can read it. If the firmware file isn't there, or the pairing happens in the wrong order, the dongle just sits there.

A note before you copy this: I used `xow` because that's what AI suggested, and I didn't know anything else existed. Only later did I see that the `xow` README itself says upgrading to [xone](https://github.com/medusalix/xone), the same author's newer kernel driver, is "highly recommended", and that `xow` hasn't been updated since April 2022. `xow` worked for me, but if you're starting fresh, look at xone first. And read the README of whatever AI recommends before you install it.

## The fix

### 1. Build and install xow

```bash
git clone https://github.com/medusalix/xow.git
cd xow
make
sudo make install
```

### 2. Install the firmware

`xow` doesn't ship Microsoft's firmware, so this script fetches it. Without it, `xow` has nothing to upload to the dongle.

```bash
sed "s|@prefix@|/usr/local|g" install/firmware.sh.in > /tmp/xow-firmware.sh
chmod +x /tmp/xow-firmware.sh
sudo /tmp/xow-firmware.sh
```

It puts the firmware at `/lib/firmware/xow_dongle.bin`. Check it's there:

```bash
ls -l /lib/firmware/xow_dongle.bin
```

### 3. Set up the systemd service

This is the service file I ended up with:

```ini
[Unit]
Description=Xbox One Wireless Dongle Driver

[Service]
Type=simple
ExecStart=/usr/local/bin/xow
Restart=on-failure
Environment="XOW_COMPATIBILITY=1"

[Install]
WantedBy=multi-user.target
```

I edited it with:

```bash
sudo SYSTEMD_EDITOR=nvim systemctl edit --full xow
```

Then enabled and started it:

```bash
sudo systemctl enable xow --now
```

### 4. Pair once over USB

I honestly don't remember whether the firmware or this step was the one that made the difference. It took all four steps together before it worked. Plug the controller in with a USB-C cable, start `xow`, and wait until the log says `Dongle initialized`. Then unplug the cable and press the pairing button on the dongle and on the controller. After that, wireless pairing worked normally.

## How I knew it worked

`journalctl -u xow` showed `Dongle initialized` and `Pairing enabled`, the controller LED went solid, and Steam picked it up as an Xbox Controller. Then the real test: the game responded.

## What I took from it

When `lsusb` sees a device, it only means Linux can see it, not that anything is driving it. Next time something "looks connected but does nothing", I'll check the firmware and the logs first.

The other lesson: always check what AI recommends. It got me to a working setup, but it pointed me at a tool whose own README tells you to use something newer. Two minutes on the project page would have told me that.

## References

- xow: <https://github.com/medusalix/xow>
- xone: <https://github.com/medusalix/xone>
- Xbox Wireless Controller: <https://www.xbox.com/en-US/accessories/controllers/xbox-wireless-controller-usb-c>
