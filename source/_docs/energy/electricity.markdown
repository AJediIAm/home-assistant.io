---
title: "Integrating your electricity usage"
description: "Add your electricity grid connection, solar panels, home battery, and devices to Home Assistant home energy management."
---

Managing electricity is the core of energy management.
In the most common setup, your home imports electricity from the grid, and you track what you use and what it costs.
Many homes also produce electricity with solar panels, store it in a home battery, and send what they don't use back to the grid.

Other setups work too:

- **An off-grid home** produces and stores all of its own electricity, without a grid connection.
- **A wind turbine** produces electricity just like solar panels do. There is no separate source for wind, so you add it as a solar source.
- **An electric vehicle** that can power your home or send energy back to the grid works like a home battery. An EV that only charges is a downstream device.

How you model your home is up to you.
Home Assistant only needs a sensor for each part that you want to track.

The **Electricity** tab of the Energy dashboard brings all of this together.
To see an example, open the [Electricity tab of the Home Assistant demo](https://demo.home-assistant.io/#/energy/electricity).

![Screenshot of the Electricity tab of the Energy dashboard, with the electricity usage and solar production graphs, the energy distribution, and the self-sufficiency gauges](/images/docs/energy/electricity-dashboard.png)

## Electricity

Electricity is measured as energy and as power:

- **Energy** is the amount of electricity used or produced over time, in units such as `Wh`, `kWh`, or `MWh`. Your meter counts it, your bill is based on it, and the Energy dashboard shows it in `kWh`.
- **Power** is how fast electricity flows at a given moment, in units such as `W` or `kW`.

Home Assistant accepts every energy unit and every power unit, and converts them for you.
For more on the difference, see [Energy vs power](/docs/energy/faq/#energy-vs-power).

### Real-time usage

A power sensor shows how much power flows at this moment.
Power sensors are optional. Add one to your grid connection, solar panels, battery, home consumption, or devices to see them on the **Now** tab and in the power graphs.
If a device only reports power, Home Assistant can create an energy sensor from it. See [Using a power sensor or a flow rate sensor](/docs/energy/faq/#using-a-power-sensor-or-a-flow-rate-sensor).

## Adding electricity grid utilities

Your grid connection is the grid utility for electricity.
It holds the energy you import from the grid and, if you send energy back, the energy you export.
For the sensors you need and the ways to read your meter, see [Sensor requirements](/docs/energy/grid-utilities/#sensor-requirements) and [Hardware](/docs/energy/grid-utilities/#hardware).
If your home is off-grid, skip to [Solar production](#solar-production).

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

Many smart meters report a separate total for peak and off-peak tariffs.
Add one grid connection per tariff, each with its own price.
Add the power sensor to only one of them: it measures your whole meter, and the same power sensor can't be used on more than one grid connection.
If your meter reports a single total, see [Split consumption by tariffs](/docs/energy/faq/#split-consumption-by-tariffs).

### Multiple grid connections

You can add more than one grid connection to track separate meters next to each other, each with its own price.
For example:

- **A separate meter for a heat pump or an EV charger**, with its own contract.
- **A dedicated connection that only exports solar production**. See [Setting up a dedicated solar export connection](/docs/energy/faq/#setting-up-a-dedicated-solar-export-connection-in-the-energy-dashboard).
- **More than one provider**, such as a utility company and an energy community, if each provider reports its own total.

If the second meter is only for information, and not billed separately, add it as a [downstream device](/docs/energy/individual-devices/) instead.

#### Subtracting a submeter from your main meter

If the second meter is a submeter behind your main meter, your main meter also counts what the submeter measures.
To track both without counting that energy twice, create a sensor that subtracts the submeter from your main meter.
Then add that sensor and the submeter as two grid connections.

You can create the sensor as a [template sensor](/integrations/template/), for example in your `configuration.yaml` file.
Replace `sensor.grid_energy_import` and `sensor.heat_pump_energy` with the entity IDs of your main meter and your submeter. Both need to use the same unit.

```yaml
template:
  - sensor:
      - name: "Grid import without heat pump"
        unit_of_measurement: "kWh"
        device_class: energy
        state_class: total
        state: >
          {{ states('sensor.grid_energy_import') | float
             - states('sensor.heat_pump_energy') | float }}
        availability: >
          {{ has_value('sensor.grid_energy_import')
             and has_value('sensor.heat_pump_energy') }}
```

The sensor uses `state_class: total` instead of `total_increasing`.
Your two meters don't report at exactly the same moment, so the difference can briefly drop.
A `total_increasing` sensor treats a larger drop as a meter reset, which inflates your totals.

### Tracking costs

Under **Cost tracking**, you choose how Home Assistant tracks the cost of the energy you import.
Under **Export compensation**, you choose what you are paid for the energy you export.
Electricity prices use a currency per energy unit, such as `EUR/kWh`.

- **A fixed price**: Use a static price.
- **A dynamic tariff**: Use an entity that reports the current price, for example from an [energy prices integration](/integrations/category/energy/energy_prices/). One grid connection is enough, because the price follows the time of day.
- **Costs calculated by your provider or meter**: Use an entity that tracks your total costs.

Fixed costs, like a standing charge, are added on the **Electricity** tab.
For details, see [Tracking costs](/docs/energy/grid-utilities/#tracking-costs) and [Adding fixed costs](/docs/energy/grid-utilities/#adding-fixed-costs).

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
