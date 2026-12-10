---
title: "Grid utilities and cost tracking"
description: "Learn how Home Assistant tracks the electricity, gas, heat, and water you get from a utility, and what they cost."
---

A grid utility delivers a resource to your home through a meter, and bills you for it.
Your connection to the electricity grid, your gas meter, your district heating meter, and your water meter are all grid utilities.
On the Energy dashboard, a grid utility is where a resource enters your home, and where Home Assistant tracks what it costs.

Not every resource comes from a grid.
An off-grid home produces and stores all of its own electricity, and many homes make their own heat with a boiler or a heat pump.
For a resource that you don't buy through a meter, there is no grid utility to add: start with what you produce or consume instead.

This page explains what all grid utilities have in common: sources, sensors, costs, and hardware.
For a specific resource, see [Electricity](/docs/energy/electricity/), [Gas](/docs/energy/gas/), [Heat](/docs/energy/heat/), or [Water](/docs/energy/water/).
To find an integration for your meter or your provider, see [Meters & monitoring](/integrations/category/energy/meters_monitoring/). For integrations that provide energy prices, see [Energy prices](/integrations/category/energy/energy_prices/).

## Utility sources

Each meter reading that you add for a grid utility is a source.
A resource can have more than one source:

- **Import and export**: For electricity, you add the energy you import from the grid and, if you send energy back, the energy you export to it.
- **Tariffs**: If your provider charges a different price at different times, you can add one source per tariff.
- **Separate meters**: For example, a meter for district heating and one for district hot water, or two water meters.

The dashboard shows each source separately.
To show all sources of the same type as one entry, see [Combining sources of the same type](/docs/energy/#combining-sources-of-the-same-type).

### Tariffs

Many providers charge a different price depending on the time of day, to encourage you to use energy when demand on the grid is low.
These periods are often called peak and off-peak.
Peak is when most people use energy, and the price is higher.
Off-peak is when demand is low, and the price is lower.

If your meter or provider reports a separate total per tariff, add each total as its own source.
If your meter reports a single total, you can split it per tariff yourself. See [Split consumption by tariffs](/docs/energy/faq/#split-consumption-by-tariffs).

A price that changes every hour, like a dynamic tariff, doesn't need separate sources.
Use one source with an entity that reports the current price, as described in [Tracking costs](#tracking-costs).

## Sensor requirements

A grid utility source needs a sensor, or a statistic provided by an integration, that measures the total amount of the resource that passes through the meter.
The sensor needs the following attributes:

- `device_class`: `energy` for electricity and heat, `gas` or `energy` for gas, and `water` for water.
- `state_class`: `total` or `total_increasing`.
- A unit that matches the device class. The page of each resource lists the units it supports.

A sensor with `state_class: total_increasing` handles meter resets. When the value drops because the meter resets or is replaced, Home Assistant starts a new cycle and keeps what was counted before.

To show real-time usage, you can add a rate sensor with `state_class: measurement`: `device_class: power` for electricity and heat, or `device_class: volume_flow_rate` for gas and water.
If you only have a rate sensor, see [Using a power sensor or a flow rate sensor](/docs/energy/faq/#using-a-power-sensor-or-a-flow-rate-sensor).

If you set up a sensor yourself, for example with the [MQTT](/integrations/mqtt/) or [Template](/integrations/template/) integration, make sure you set the `device_class`, `state_class`, and `unit_of_measurement`.

## Tracking costs

Home Assistant can calculate what each source costs.
You choose how under **Cost tracking**, when you add or edit a source on the {% my config_energy title="energy configuration page" %}.
The options are the same for every resource:

- **Do not track costs**: The source is shown without costs.
- **Use an entity tracking the total costs**: Select an entity that reports the total costs of this source. Use this when your provider or meter already calculates the costs for you.
- **Use an entity with current price**: Select an entity that reports the current price per unit. Use this when the price changes, for example with a dynamic tariff.
- **Use a static price**: Enter a fixed price per unit. Use this when you pay the same price all the time.

The unit of the price must match what your meter measures.
Use a price per energy unit, such as `EUR/kWh`, for a meter that measures energy, and a price per volume unit, such as `EUR/m³`, for a meter that measures volume.
If the unit doesn't match, Home Assistant shows a warning.

### Export compensation

For electricity that you send back to the grid, you set what you are paid under **Export compensation**.
It offers the same options as **Cost tracking**.
The compensation is subtracted from your costs on the dashboard.

## Adding fixed costs

Some costs on your bill don't depend on how much you use.
Examples are a daily standing charge, a monthly network fee, or a yearly connection fee.
Add them as fixed costs, so the costs on the Energy dashboard match your bill.

1. Go to {% my config_energy title="**Settings** > **Dashboards** > **Energy**" %}.
2. Open the tab of the resource, such as **Electricity**, **Gas**, **Water**, or **Heat**.
   - The **Fixed costs** card is shown once the tab has a grid utility source.
3. Select **Add fixed cost**.
4. Enter a **Name** and choose the **Period**: **Every day**, **Every month**, or **Every year**.
5. Under **Amount**, choose how to set the amount:
   - **Use a fixed amount**: Enter the amount in your currency. Use a negative amount for a rebate or a credit.
   - **Use an entity with the current amount**: Select an entity whose state is the amount for each period. Its unit must be your currency, or your currency per period, such as `EUR/day` for a daily cost.
6. Select **Save**.

You can add several fixed costs to each tab, for example a daily standing charge and a monthly fee.

### When fixed costs are added

The amount is added once at the start of each period, in the time zone of Home Assistant: at midnight for a daily cost, on the first day of the month for a monthly cost, and on January 1 for a yearly cost.
When you add a fixed cost, the amount for the current period is added right away.

- If you change the amount, the new amount is used from the next period. Costs that were already added keep the old amount.
- If Home Assistant was not running at the start of a period, the missed amounts are added when it starts again.
- If the amount comes from an entity that has no valid number, or the wrong unit, at the start of a period, the amount is added as soon as the entity reports a valid amount.

## Usage data from your provider

Some providers offer an integration that brings your usage, and sometimes your costs, into Home Assistant.
Often, such an integration provides long-term statistics directly, instead of a sensor.
These statistics don't appear as entities on the integration page, but you can select them when you add a source.

Select the consumption statistic that the integration's documentation describes.
Billing summaries and usage forecasts on the integration page serve a different purpose.

Data from a provider can arrive a few days late.
If the Energy dashboard has no data for today, select an earlier date for which your provider has released data.

To find an integration for your provider, see [Meters & monitoring](/integrations/category/energy/meters_monitoring/).

## Hardware

Home Assistant needs to know how much of a resource flows through your meter.
This section covers the common ways to read an electricity meter. Several of them, like a P1 port, AI-on-the-edge-device, and RTL-SDR, also read gas or water meters.
For meters that only measure gas, heat, or water, see [Gas](/docs/energy/gas/), [Heat](/docs/energy/heat/), or [Water](/docs/energy/water/).
To browse integrations for meters, see [Meters & monitoring](/integrations/category/energy/meters_monitoring/).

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

Some energy providers offer integrations that provide real-time or historical usage data to Home Assistant.
See [Usage data from your provider](#usage-data-from-your-provider).

_Disclaimer: Some links on this page are affiliate links helping support the Home Assistant project._
