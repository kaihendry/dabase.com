---
title: "Reading the Heat Pump Locally: eBUS Adapter Stick C6 and ebusd"
description: "Tapping the Vaillant aroTHERM plus eBUS with an eBUS Adapter Stick C6 and ebusd, for 678 local Home Assistant entities instead of a rate-limited cloud API: wiring, MQTT discovery, and a heat pump model with no config file."
date: 2026-08-14T11:20:00+01:00
tags: [home-energy]
thumbnail: preview.jpg
image_alt: "The eBUS adapter and its packaging"
---

After [our heat pump install](../vaillant-arotherm-plus-heat-pump/), Home Assistant read it through
Vaillant's cloud API with [mypyllant](https://github.com/signalkraft/mypyllant-component). That
polls every 30 minutes, under strict quotas. A €23 stick on the heat pump's own two-wire bus,
**eBUS**, gives far more data, locally, every few seconds.

<a href="ebus-adapter-installed.avif"><img src="ebus-adapter-installed.avif" alt="The eBUS adapter sitting on top of the Vaillant indoor unit, with black and yellow wires running to two Wago connectors beneath the myVAILLANT connect box"></a>

| | Cloud API | eBUS |
|---|---|---|
| Update interval | 30 min | seconds |
| Entities | ~50 | 678 |
| Quota | strict | none |
| Works if internet is down | no | yes |

**eBUS is not EEBUS.** EEBUS is an unrelated IP standard for energy managers such as
[evcc](https://evcc.io/). Ignore the "EEBUS gateway info" screen in the myVAILLANT app.

## The adapter

The [eBUS Adapter Stick C6](https://adapter.ebusd.eu/v5-c6/stick) cost me €28.90 delivered from
[Elecrow](https://www.elecrow.com/ebus-adapter-stick-c6.html). It is galvanically isolated and
draws nothing from the bus, so it needs a USB supply nearby. WiFi was fine without the Ethernet
option.

<a href="ebus-adapter-unboxing.avif"><img src="ebus-adapter-unboxing.avif" alt="The eBUS Adapter Stick C6 out of its antistatic bag, with the pluggable green two-pin terminal block alongside" style="max-width:50%"></a>

1. Update the firmware first; mine was six months old. Use the
   [web flasher](https://adapter.ebusd.eu/v5-c6/firmware.en.html) in Chrome or Edge, which also
   sets up WiFi.
2. Keep the default, enhanced protocol over TCP.
3. Give the adapter a fixed IP address, then copy its device string: `ens:192.168.1.81:9999`.

## Wiring

eBUS is a parallel bus, so you can join it at any device's bus terminals. Polarity doesn't matter
to the adapter. Vaillant specify 0.75 mm² two-core cable, 50 m maximum in total.

I joined at the myVAILLANT connect box, which has only low-voltage terminals. The indoor unit has a
`BUS` terminal too, but its enclosure contains 230 V: isolate it and verify it's dead first.

Use two Wago 221 connectors, one per conductor. Each takes the existing core, a short tail back to
the terminal, and the adapter's core. The adapter's green connector unplugs, so you can wire it in
your hand.

When the adapter's status page says `eBUS signal: acquired`, you're done.

<a href="ebus-signal-acquired.avif"><img src="ebus-signal-acquired.avif" alt="Adapter status page showing eBUS signal acquired" style="max-width:50%"></a>

## ebusd

[ebusd](https://github.com/john30/ebusd) and an MQTT broker run beside Home Assistant on a
Raspberry Pi:

```yaml
  mosquitto:
    image: "eclipse-mosquitto:2"
    container_name: mosquitto
    network_mode: host
    restart: unless-stopped
    volumes:
      - /home/hendry/homeassistant/mosquitto/config:/mosquitto/config:ro
      - /home/hendry/homeassistant/mosquitto/data:/mosquitto/data

  ebusd:
    image: "john30/ebusd:latest"
    container_name: ebusd
    network_mode: host
    restart: unless-stopped
    depends_on:
      - mosquitto
    command:
      - --foreground
      - --device=ens:192.168.1.81:9999
      - --scanconfig
      - --mqtthost=127.0.0.1
      - --mqttport=1883
      - --mqttjson
      - --mqttretain
      - --mqttint=/etc/ebusd/mqtt-hassio.cfg
      - --httpport=8889
```

- **`--mqttretain` cost me an hour.** Without it, Home Assistant misses the discovery messages
  unless it is already listening when ebusd starts.
- `--mqttint` turns on Home Assistant discovery. The file ships in the image.
- `--foreground` stops the container exiting immediately.

In Home Assistant, go to **Settings → Devices & Services → Add Integration → MQTT** and enter broker
`127.0.0.1`, port `1883`. An `ebusd` device appears even before you wire up the bus, so you can test
the software first.

<a href="home-assistant-ebusd.avif"><img src="home-assistant-ebusd.avif" alt="Home Assistant showing the ebusd device with global running, scan, signal and uptime sensors" style="max-width:50%"></a>

## Fixing the missing HMUX0 config

ebusd found the heat pump but had no definitions for it:

```
unable to load scan config 08: no file from vaillant with prefix 08
matches ID "hmux0", SW0406, HW0504
```

This is [a known gap](https://github.com/john30/ebusd-configuration/issues/540). The workaround is
to mirror the config and copy the older `hmu` file to the new name:

```bash
mkdir -p ebusd-config/vaillant
# fetch https://ebus.github.io/en/{broadcast,memory}.csv and en/vaillant/*.csv
cp ebusd-config/vaillant/08.hmu.csv ebusd-config/vaillant/08.hmux0.csv
```

Mount that directory in the container and point `--configpath` at it. It's a partial fit: some
messages fail to decode, and the mirror no longer gets upstream updates. ebusd can also write
settings such as the heat curve, so take extra care when the config only partly matches.

**Update, December 2026:** a reader has since
[worked through the HMUX0 messages](https://github.com/john30/ebusd-configuration/issues/637#issuecomment-6470998749),
listing which ones work, which are misnamed and how to get a live COP. There is also a
[proposed upstream config](https://github.com/john30/ebusd-configuration/pull/707). Start there
before copying my workaround.

## What you get

Everything is in Home Assistant, and ebusd has its own JSON API:

```bash
curl 'http://five:8889/data/hmux0?def=0'
```

One reading from 22 December, with the heating running:

| | |
|---|---|
| Outside | 7.0 °C |
| Flow / return | 35.5 °C / 32.0 °C |
| Electrical input | 415 W |
| Compressor starts | 764 |
| Compressor hours | 1,527 |

Some fields say `no data stored` until ebusd has polled them or seen them on the bus.

## Not enough for heatpumpmonitor.org

I hoped to contribute to [heatpumpmonitor.org](https://heatpumpmonitor.org/), the open dataset of
real heat pump installations. It requires certified electricity and heat meters, so that systems
can be compared fairly. eBUS only has Vaillant's own figures.

Their [Level 3 bundle](https://shop.openenergymonitor.com/level-3-heat-pump-monitoring-bundle-emonhp/)
would fix that for £582, plus a partial drain-down to fit the heat meter. For my own decisions, the
stick is enough.
