---
title: "Downstream devices"
description: "Learn how to track what your whole home and your individual devices use in Home Assistant home energy management."
---

Downstream devices measure what is used inside your home, behind your grid utilities, solar panels, and battery.
Your sources tell you how much came in. Downstream devices tell you where it went.

There are two kinds:

- **Home consumption**: one meter that measures your whole home, such as a main-panel energy monitor.
- **Individual devices**: the devices you want to track separately, such as a washing machine on a smart plug, an EV charger, or an irrigation system.

You can track individual devices for electricity, gas, water, and heat. Home consumption is available for electricity.
Whatever your individual devices don't account for is shown as untracked.

To find integrations for energy monitors and EV chargers, see [Meters & monitoring](/integrations/category/energy/meters_monitoring/) and [EV charging](/integrations/category/energy/ev_charging/).

<img src='/images/docs/energy/devices.png' alt='Graphic showing energy flowing from the home to individual devices.' style='border: 0;box-shadow: none; display: block; max-height: 400px; margin: 0 auto;'>

## Sensor requirements

A downstream device needs a sensor that measures the total amount the device used:

- `device_class`: `energy` for electricity and heat, `gas` or `energy` for gas, and `water` for water.
- `state_class`: `total` or `total_increasing`.
- A unit that matches the device class.

To show real-time usage, you can add a rate sensor with `state_class: measurement`: `device_class: power` for electricity and heat, or `device_class: volume_flow_rate` for gas and water.

## Home consumption

Home Assistant calculates the total consumption of your home from your grid connection, solar panels, and battery.
If you have a meter that measures your whole home, such as a main-panel energy monitor, you can use its reading instead.
Add it as your home meter, not as an individual device. As an individual device, it would count as one more device, and show up twice in the energy flow.

When you add a home meter:

- The meter replaces the calculated total consumption of your home.
- Individual devices stay a breakdown of this total. Consumption that your devices don't cover is shown as untracked.
- Grid, solar, and battery values always come from their own sensors. The home meter doesn't change them. If the home meter reads higher than your sources, the difference is shown under your home's name in the energy usage graph. If it reads lower, the sources are still shown as measured.

You can add one home meter.

### Adding a home meter

1. Go to {% my config_energy title="**Settings** > **Dashboards** > **Energy**" %}.
2. In the **Home consumption** section, select **Add home meter**.
3. Select the energy sensor and, optionally, the power sensor.
4. Optional: Enter a display name. If you leave it empty, the name of your home is used.
5. Select **Save**.

## Individual devices

Individual devices show the impact of a single device, or a group of devices, on your total consumption.

### Electricity devices

- **Smart plugs** sit between the device and the outlet, and measure the energy flowing through the device. Depending on what protocols you use at home, you can use Zigbee, Z-Wave, or Wi-Fi based plugs.
- **Smart relays** sit behind your "normal" switches and make them smart. You can then control the devices from Home Assistant and from the connected buttons or switches.
- **Circuit monitors** measure the circuits in your electrical panel, for example with CT clamps.

### Gas devices

Many smart appliances that use gas, such as boilers and water heaters, report their consumption to Home Assistant.
For more on gas metering hardware and integrations, see [Gas](/docs/energy/gas/).

### Water devices

For tracking individual water devices, you can use:

- Smart water meters with device-level monitoring capabilities.
- Inline flow meters that measure water flowing to specific appliances.
- Smart appliances, such as washing machines and dishwashers, that report their own water consumption.

For more on water metering hardware and integrations, see [Water](/docs/energy/water/).

### Heat devices

If you get your heat from a district heating network, you can track parts of your heat usage separately, for example with a heat meter for one floor or for your hot water.
For more on heat meters, see [Heat](/docs/energy/heat/).

### Devices with only a power or flow rate sensor

Some devices, such as air conditioning units, only provide a power sensor, measured in watts. You can add such a device with its power sensor, and Home Assistant offers to create an energy sensor that calculates the energy from it. The same works for gas and water devices with a flow rate sensor. For details, refer to [Using a power sensor or a flow rate sensor](/docs/energy/faq/#using-a-power-sensor-or-a-flow-rate-sensor). If you want to choose the settings of that sensor yourself, create it first with the [Integration (Riemann sum integral) integration](/integrations/integration/#energy), and then add it as an individual device. For information on setting up an entity for use in the **Energy** dashboard, refer to [troubleshooting missing entities](/docs/energy/faq/#symptom-the-sensor-doesnt-appear-in-the-selection-list).

## Upstream devices and hierarchies

You can create a hierarchy of devices by setting one device as an "upstream device" of another. This means you can establish parent-child relationships between devices within your energy configuration. This works for electricity, gas, water, and heat devices.

For example, imagine having a breaker monitoring the total energy consumption of a circuit, but also separately tracking individual devices connected to that circuit.

For water usage, you might have a main water line meter and individual meters for appliances like washing machines or dishwashers. Without setting the device hierarchies, Home Assistant might double-count this usage. By setting the hierarchy, it understands these relationships and accurately shows the individual device usage without duplication.
To set up an upstream device relationship:

1. Add an energy, water, gas, or heat consumption entity as an individual device.
2. Then, when configuring other individual devices, you can select the previously added individual entity as their upstream device.

This hierarchical view helps you understand which devices are consuming energy, water, gas, or heat from which sources, and prevents usage from being counted multiple times.

{% important %}
To set up a hierarchy, you must first add all related entities as individual devices in the energy dashboard. Only devices that are already listed under individual devices can be selected as "upstream device" for other devices.
{% endimportant %}
