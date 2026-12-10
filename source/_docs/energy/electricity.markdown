---
title: "Integrating your electricity usage"
description: "Learn how to add your electricity grid connection, solar panels, home battery, and devices to Home Assistant home energy management."
---

Almost every home is connected to the electricity grid.
Your electricity meter measures the energy you import from the grid and, if you produce your own, the energy you export to it.
Electricity is the resource Home Assistant can show in the most detail: besides your grid connection, you can add solar panels, a home battery, and the devices that use it.
The **Electricity** tab of the Energy dashboard brings all of this together.

<img src='/images/docs/energy/grid.png' alt='Graphic showing energy flowing from the grid to Home Assistant.' style='border: 0;box-shadow: none; display: block; max-height: 400px; margin: 0 auto;'>

## Requirements

To add your grid connection, you need a sensor that measures the total energy you import from the grid.
If you send energy back, you also need a sensor that measures the total energy you export.
These sensors need the following attributes:

- `device_class: energy`
- `state_class: total` or `state_class: total_increasing`
- An energy unit, such as Wh or kWh

Statistics that an integration provides directly also work, even though they don't appear as sensor entities.

To show real-time power, you also need a power sensor with `device_class: power`, `state_class: measurement`, and a unit such as W or kW.
If you only have a power sensor, you can create an energy sensor from it with the [Integration (Riemann sum integral)](/integrations/integration/#energy) integration.

If you set up the sensors yourself, for example with the [MQTT](/integrations/mqtt/) or [Template](/integrations/template/) integration, make sure you set the `device_class`, `state_class`, and `unit_of_measurement`.
Don't have a sensor yet? See [Hardware](#hardware).

## Adding electricity to the Energy dashboard

1. Go to {% my config_energy title="**Settings** > **Dashboards** > **Energy**" %}.
2. Under **Electricity grid**, select **Add grid connection**.
3. Under **Energy imported from grid**, select the statistic for the energy you import.
4. If you send energy back, under **Energy exported to grid**, select the statistic for the energy you export.
5. Optional: To show real-time power, set **Type of power measurement** and select your power sensor or sensors.
   - If you select **Two sensors**, select one sensor for **Power imported from grid** and one for **Power exported to grid**.
6. Optional: Under **Cost tracking** and **Export compensation**, choose how Home Assistant tracks your costs. See [Tracking costs](#tracking-costs).
7. Select **Save**.

Only compatible statistics are available for selection.

If your provider uses multiple tariffs, add one grid connection per tariff, each with its own import statistic and, if applicable, export statistic.
Because a power sensor measures your whole meter, you only need to add it to one of the connections.
The same power sensor can't be used on more than one grid connection.

## Tracking costs

Electricity costs work the same way as the costs of every grid utility.
You can use a static price, an entity with the current price, or an entity that tracks your total costs.
For the energy you export, you set what you are paid separately, under **Export compensation**.
Electricity prices use a currency per energy unit, such as EUR/kWh.

Fixed costs, like a standing charge, are added on the **Electricity** tab.
For all options, see [Tracking costs](/docs/energy/grid-utilities/#tracking-costs) and [Adding fixed costs](/docs/energy/grid-utilities/#adding-fixed-costs).

If your solar panels have their own grid connection that only exports, see [Setting up a dedicated solar export connection](/docs/energy/faq/#setting-up-a-dedicated-solar-export-connection-in-the-energy-dashboard).

## Real-time usage

A power sensor shows how much power flows through your grid connection right now.
It adds the real-time and historical power views to the dashboard, such as the **Now** tab.
The energy totals work without it.

## Solar production

Solar panels produce electricity that you don't have to buy.
With your production on the dashboard, Home Assistant shows how much of it you use yourself, and how self-sufficient your home is.
For hardware and setup steps, see [Solar panels](/docs/energy/solar-panels/).

## Home battery storage

A home battery stores electricity for later, so what your solar panels produce during the day can supply your home in the evening.
Home Assistant shows where the stored energy comes from and where it goes.
For hardware and setup steps, see [Home batteries](/docs/energy/battery/).

## Consumers

Your grid connection and solar panels tell you how much electricity came in.
To see where it went, add the devices you want to track as [individual devices](/docs/energy/individual-devices/), for example with smart plugs.
If you have a meter that measures your whole home, add it as [home consumption](/docs/energy/home-consumption/).

## Hardware

Home Assistant needs to know the amount of energy flowing through your meter. This data can be tracked in various ways.

### Connect to your meter

The best way to get this data is directly from your electricity meter that sits between your house and the grid. In certain countries these meters contain standardized ways of reading out the information locally.

#### Connect using a P1 port

The P1 port is a standardized port in the Netherlands, Belgium and Luxembourg. A P1 reader can connect to this port and receive real-time information.

We have worked with creator [Marcel Zuidwijk](https://www.zuidwijk.com) to develop [SlimmeLezer+](https://www.zuidwijk.com/product/slimmelezer-plus/). It's an affordable P1 reader powered by [ESPHome](https://esphome.io) that will seamlessly integrate this information in Home Assistant. It is being sold on [his website](https://www.zuidwijk.com/product/slimmelezer-plus/) and the firmware is open source [on GitHub](https://github.com/zuidwijk/dsmr).

![Photo of SlimmeLezer attached to a smart electricity meter](/images/docs/energy/slimmelezer.jpg)

#### Connect via Zigbee Energy Profile

The Zigbee Energy Profile is a wireless energy standard to provide real-time information about electricity usage. This standard is available in some meters in the US, UK, Canada, and Australia. This is not "normal" Zigbee as implemented by Home Assistant but requires special certified hardware and often requires that the Zigbee connection be provisioned by your utility. As such, your utility, assuming they support this at all, will have a list of currently supported hardware.

The [Rainforest Automation Eagle](/integrations/rainforest_eagle) is one such device that implements this which supports a local API and is compatible with Home Assistant.

#### Reading the meter via a pulse counter

Many meters, including older ones, have an LED that will flash whenever energy passes through it. For example, each flash is a 1/1000th kWh. By monitoring the time between flashes it’s possible to determine the energy consumption.

We have developed [Home Assistant Glow](https://github.com/klaasnicolaas/home-assistant-glow), an open source solution powered by ESPHome's [pulse meter sensor](https://esphome.io/components/sensor/pulse_meter/). You put it on top of the activity LED of your electricity meter and it will bring your consumption into Home Assistant.

![Photo of Home Assistant Glow attached to an electricity meter](/images/docs/energy/home-assistant-glow.jpg)

#### Reading the meter via IEC62056-21

The IEC62056-21 is a common protocol not only for electric meters. It uses an infrared port to read data.
[Aquaticus](https://github.com/aquaticus) has created an [ESPHome component](https://community.home-assistant.io/t/555236) for reading this data. [PiggyMeter](https://aquaticus.info/meter.html) is a complete project that allows easy installation.
![Photo of PiggyMeter attached to an electricity meter](https://aquaticus.info/_images/meter_and_probe.png)

#### Using (Smart Message Language) interface

In countries like Germany, SML (Smart Message Language) is used typically. ESPHome's [SML (Smart Message Language)](https://esphome.io/components/sml/) is one way to integrate it. If you prefer to integrate it via MQTT, [sml2mqtt](https://github.com/spacemanspiff2007/sml2mqtt) is another open source option.

#### Read the meter using an AI-on-the-edge-device

[AI-on-the-edge-device](https://github.com/jomjol/AI-on-the-edge-device) is a project running on an ESP32-CAM and can be fully integrated into Home Assistant using the Home Assistant discovery functionality of MQTT. It digitalizes your gas/water/electricity meter display and provides its data in various ways.

![Photo of the AI-on-the-edge-device Workflow](/images/docs/energy/ai-on-the-edge-device.jpg)

#### Reading the meter wirelessly via RTL-SDR

{% include energy/rtl_sdr.md %}

### Using a CT clamp sensor

{% include energy/ct_clamp.md %}

### Data provided by your energy provider

Some energy providers offer integrations that provide real-time or historical energy usage data to Home Assistant.
For how to use their data, see [Usage data from your provider](/docs/energy/grid-utilities/#usage-data-from-your-provider).

## Troubleshooting

{% details "My energy or power sensor isn't listed when I add a grid connection" %}

<h3 class="no_toc">Symptom</h3>

The sensor doesn't appear in the list when you add or edit a grid connection.

#### Resolution

1. Check that the sensor has the attributes listed under [Requirements](#requirements).
2. Check that its value is recorded by the [Recorder](/integrations/recorder/).

For more checks, see [The sensor doesn't appear in the selection list](/docs/energy/faq/#symptom-the-sensor-doesnt-appear-in-the-selection-list).

{% enddetails %}

{% details "The Energy dashboard has no data for today" %}

<h3 class="no_toc">Symptom</h3>

Your grid connection uses data from your energy provider, and the dashboard shows nothing for today.

#### Description

Data from a provider can arrive a few days late.

#### Resolution

Select an earlier date for which your provider has released data.

{% enddetails %}

[Energy integrations](/integrations/#energy)

_Disclaimer: Some links on this page are affiliate links helping support the Home Assistant project._
