---
title: "Integrating your electricity usage"
description: "Learn how to add electricity grid, solar panels, home battery, and devices to Home Assistant home energy management."
---

Managing electricity is the core of energy management.
Almost every home uses electricity from the grid or off-grid.
Electricity can come from the grid, from your own solar panels, or from a home battery.
An off-grid home produces and stores all of its own electricity.
The **Electricity** tab of the Energy dashboard brings all of this together.
To see an example, open the [Electricity tab of the Home Assistant demo](https://demo.home-assistant.io/#/energy/electricity).

<img src='/images/docs/energy/grid.png' alt='Graphic showing energy flowing from the grid to Home Assistant.' style='border: 0;box-shadow: none; display: block; max-height: 400px; margin: 0 auto;'>

## Electricity

Electricity is measured in two ways:

- **Energy** is the amount of electricity used or produced over time. Your meter counts it, and your bill is based on it. Home Assistant accepts every energy unit, such as Wh, kWh, MWh, or GJ, and shows electricity in kWh.
- **Power** is how fast electricity flows at a given moment. Home Assistant accepts every power unit, such as W or kW.

The Energy dashboard is built on energy.
Power is optional, and adds a view of what is happening right now.
For more on the difference, see [Energy vs power](/docs/energy/faq/#energy-vs-power).

### Real-time usage

A power sensor shows how much power flows at this moment.
You can add one to your grid connection, solar panels, home battery, home consumption, and individual devices.
Power sensors add the real-time and historical power views, such as the **Now** tab.
The energy totals work without them.

If a device only reports power, Home Assistant can create an energy sensor from it. See [Using a power sensor or a flow rate sensor](/docs/energy/faq/#using-a-power-sensor-or-a-flow-rate-sensor).

## Adding electricity grid utilities

Your grid connection is the grid utility for electricity.
It holds the energy you import from the grid and, if you send energy back, the energy you export, each with its own cost.
If your home is off-grid, skip this section and start with [Solar production](#solar-production).

For the sensors you need, see [Sensor requirements](/docs/energy/grid-utilities/#sensor-requirements).
For ways to read your meter, see [Hardware](/docs/energy/grid-utilities/#hardware).

### Common grid connections

- **One meter**: Add one grid connection, with the energy you import and, if you send energy back, the energy you export.
- **Peak and off-peak tariffs**: Many smart meters report a total per tariff. Add one grid connection per tariff. If your meter reports a single total, see [Split consumption by tariffs](/docs/energy/faq/#split-consumption-by-tariffs).
- **A dynamic tariff**: Add one grid connection, and track its cost with an entity that reports the current price.
- **A separate meter for a heat pump or an EV charger**: If it has its own contract, add it as a second grid connection. If it sits behind your main meter, add it as a [downstream device](/docs/energy/individual-devices/) instead.
- **A dedicated export connection for solar panels**: See [Setting up a dedicated solar export connection](/docs/energy/faq/#setting-up-a-dedicated-solar-export-connection-in-the-energy-dashboard).
- **More than one provider**, such as a utility company and an energy community: If each provider reports its own total, add each as a grid connection with its own price. Don't also add a meter total that already includes them, or that energy is counted twice.

### Adding a grid connection

1. Go to {% my config_energy title="**Settings** > **Dashboards** > **Energy**" %}.
2. Under **Electricity grid**, select **Add grid connection**.
3. Under **Energy imported from grid**, select the statistic for the energy you import.
4. If you send energy back, under **Energy exported to grid**, select the statistic for the energy you export.
5. Optional: To show real-time power, set **Type of power measurement** and select your power sensor or sensors.
   - If you select **Two sensors**, select one sensor for **Power imported from grid** and one for **Power exported to grid**.
6. Optional: Under **Cost tracking** and **Export compensation**, choose how Home Assistant tracks your costs. See [Tracking costs](#tracking-costs).
7. Select **Save**.

Only compatible statistics are available for selection.
If you add one grid connection per tariff, add the power sensor to only one of them: it measures your whole meter, and the same power sensor can't be used on more than one grid connection.

### Tracking costs

Electricity costs work the same way as the costs of every grid utility.
You can use a static price, an entity with the current price, or an entity that tracks your total costs.
For the energy you export, you set what you are paid separately, under **Export compensation**.
Electricity prices use a currency per energy unit, such as EUR/kWh.
Fixed costs, like a standing charge, are added on the **Electricity** tab.

For all options, see [Tracking costs](/docs/energy/grid-utilities/#tracking-costs) and [Adding fixed costs](/docs/energy/grid-utilities/#adding-fixed-costs).

## Solar production

Solar panels produce electricity that you don't have to buy.
With your production on the dashboard, Home Assistant shows how much of it you use yourself, and how self-sufficient your home is.
For hardware and setup steps, see [Solar panels](/docs/energy/solar-panels/).

## Home battery storage

A home battery stores electricity for later, so what your solar panels produce during the day can supply your home in the evening.
Home Assistant shows where the stored energy comes from and where it goes.
For hardware and setup steps, see [Home batteries](/docs/energy/battery/).

## Downstream devices

Your grid connection, solar panels, and battery tell you how much electricity came in.
Downstream devices tell you where it went: a meter for your whole home, and the individual devices you want to track, for example with smart plugs.
For hardware and setup steps, see [Downstream devices](/docs/energy/individual-devices/).

## Troubleshooting

{% details "My energy or power sensor isn't listed when I add a grid connection" %}

<h3 class="no_toc">Symptom</h3>

The sensor doesn't appear in the list when you add or edit a grid connection.

#### Resolution

1. Check that the sensor has the attributes listed under [Sensor requirements](/docs/energy/grid-utilities/#sensor-requirements).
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
