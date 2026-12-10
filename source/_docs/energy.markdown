---
title: "Home energy management"
description: "Track and understand how energy is used in your home with Home Assistant. See where your power is going, get the most out of your solar panels, and save money on your bills."
toc: false
---

Your home runs on natural resources.
Electricity, gas, water, and heat flow in, and for most homes the only moment anyone finds out how much was used is when the bill arrives.
The Energy dashboard gives you that picture while you can still act on it: where each resource comes from, when you use it, what it costs, and how much of it you produce yourself.
With that insight, you can make informed decisions, from running the dishwasher when electricity is cheap or the sun is out, to checking whether the change you made last month actually saved anything.

{% my energy badge %}

The dashboard follows those resources through your home.
You see what you draw from the grid and what you send back to it, how much your solar panels produce and how much of that you use yourself, how your home battery charges and discharges, and how much each individual device consumes.
You can start with a single source, even just your electricity meter, and add more as you go.
Every source you add makes the picture more complete.

<img src='/images/docs/energy/energy-overview.png' alt='Diagram of the resources that flow through a home: electricity, gas, heat, and water arriving from the grid, solar production, battery storage, and the devices that consume them.' style='border: 0;box-shadow: none;'>

## Energy management

Electricity is where most homes start, and it is the resource Home Assistant can show in the most detail.
The dashboard builds that picture from what you buy, what you produce, what you store, and what you use it for.

### Grid utilities

A grid connection is the point where electricity enters your home, and it is the part of the dashboard that knows about money.
You track the energy you import from the grid, and the energy you export to it if you send some back.

Home Assistant can work out what that costs in a few ways:

- A static price per unit, if you pay the same amount per kWh all year.
- A price that follows an entity, for a contract with hourly or daily rates.
- An entity that already reports your total cost, if your provider or meter does the calculation for you.

On top of the price per unit, you can add fixed costs: the standing charges you pay per day, month, or year, no matter how much you use.
Many providers also split the day into peak and off-peak tariffs, which you add as one grid connection per tariff.

For hardware, setup steps, and tariffs, see [Electricity grid](/docs/energy/electricity-grid/).

### Solar production

Solar panels are a source you own, so the energy they produce is energy you do not have to buy.
Once your production is on the dashboard, it shows more than a daily total:

- What your panels are expected to produce, if you add a solar forecast integration such as [Forecast.Solar](/integrations/forecast_solar).
- How much of your production you used yourself instead of returning it to the grid.
- How self-sufficient your home is, which is how much of what you used came from your own production rather than from the grid.

Both of these are shown as gauges on the dashboard.
To read more about the cards behind them, see [Energy cards](/dashboards/energy/).

For hardware and setup steps, see [Solar panels](/docs/energy/solar-panels/).

### Home battery storage

A home battery stores electricity for later, so the energy your panels produce at noon can run your home in the evening, or you can charge while prices are low.
Home Assistant tracks the energy that goes into your battery and the energy that comes back out.

If your battery reports them, you can add its state of charge and its usable capacity, so the dashboard can also show how full it is.
Batteries that measure each direction separately show where the stored energy came from and where it went.
For batteries that only report a total in and out, Home Assistant estimates those flows.

For hardware and setup steps, see [Home batteries](/docs/energy/battery/).

### Individual devices

Your sources tell you how much came in.
Individual devices tell you where it went.
Add a smart plug, a circuit monitor, or an appliance that reports its own consumption, and it gets its own place in the breakdown.
Whatever your devices do not account for is shown as untracked.

Devices can sit behind one another, like a washing machine on a monitored circuit.
Setting the upstream device keeps that consumption from being counted twice.

If you have a meter that measures your whole home, add it as [home consumption](/docs/energy/home-consumption/).
It replaces the total that Home Assistant calculates from your grid, solar, and battery sources, and your devices stay the breakdown of that total.

For hardware and setup steps, see [Individual devices](/docs/energy/individual-devices/).

## Energy and resource management

Not everything your home uses is electricity, and not everything is measured in kWh.
Home Assistant currently manages four resources, each with its own tab on the Energy dashboard:

- [Electricity](/docs/energy/electricity-grid/) covers what you import and export, what you produce, what you store, and what your devices use. It is the only resource that has production and storage today.
- [Gas](/docs/energy/gas/) covers the gas your meter records, for heating, hot water, and cooking.
- [Heat](/docs/energy/heat/) covers the heat delivered to your home, usually by a district heating network and measured by a heat meter.
- [Water](/docs/energy/water/) covers the water your meter records. Water is not energy, but it is a resource worth watching, and its use is often tied to energy use.

Cost tracking works the same way for all four, so what you set up for one resource is familiar on the next.
The **Summary** tab brings them together for the period you select, so you can compare a cold week against a mild one across every resource at once.

The **Now** tab answers a different question.
The rest of the dashboard works with totals: how much you used in an hour, a day, or a month, and what it cost.
Those totals come from long-term statistics, which are recorded per hour.
The **Now** tab works with rates instead, such as the power flowing through your meter at this moment, or the water flowing through it per minute.
It describes the present instead of a period, so it sits on its own tab, with its own cards and its own sensors.

## Setting up the Energy dashboard

Home Assistant is open and works with hardware from many different brands, so you are not locked into one ecosystem. Any energy monitor, smart plug, solar inverter, or utility meter that integrates with Home Assistant can feed data into the Energy dashboard.

To add energy data to the dashboard, start with the type of source or device you want to track:

- [Integrate your energy use from the electricity grid](/docs/energy/electricity-grid/)
- [Integrate your solar panels](/docs/energy/solar-panels/)
- [Integrate your home consumption](/docs/energy/home-consumption/)
- [Integrate your home batteries](/docs/energy/battery/)
- [Integrate your gas consumption](/docs/energy/gas/)
- [Integrate your water consumption](/docs/energy/water/)
- [Integrate your heat consumption](/docs/energy/heat/)
- [Integrate individual devices](/docs/energy/individual-devices/)

If you have a sensor that returns instantaneous power readings (W or kW), then to add a sensor that returns energy usage or generation (kWh), refer to the [Riemann sum integral integration](/integrations/integration/#energy).

You can also configure power sensors alongside energy sensors in the Energy dashboard. Power inputs accept sensors with `state_class: measurement` and appropriate units (for example `W` or `kW`).

### Adding suggested meters

Home Assistant suggests the energy, gas, and water meters you have that are not on the Energy dashboard yet.
You can add a suggested meter in a few steps, without searching for its sensor.
Only meters that already have long-term statistics are suggested.
If a meter you expect is missing, see [The sensor doesn't appear in the selection list](/docs/energy/faq/#symptom-the-sensor-doesnt-appear-in-the-selection-list).

1. Go to {% my config_energy title="**Settings** > **Dashboards** > **Energy**" %}.
2. Open the **Electricity**, **Gas**, or **Water** tab.
   - If there are meters to suggest, they are listed at the top of the tab.
3. If a meter has an **Add as** list, choose what the meter measures, such as **Grid consumption**, **Solar production**, or **Individual device**.
4. Select **Add**.
   - The settings for that source or device open, with the meter already selected.
5. Check the settings and select **Save**.
   - Result: The meter is added to your Energy dashboard.

If you don't want to add a meter, select **Dismiss**.
The meter is no longer suggested to you, but you can still add it manually.

<a id="customizing-the-energy-dashboard"></a>

## Configuring the Energy dashboard

The Energy dashboard is generated from the energy sources and devices you configure. You can show or hide individual cards without changing your energy sources. This lets you keep the dashboard focused on the graphs and summaries you use most.

{% my config_energy badge %}

Before you configure the dashboard, add at least one energy source or device. If no sources or devices are configured, the **Customize energy** dialog has no cards to show.

To show or hide cards on the Energy dashboard:

1. Go to {% my config_energy title="**Settings** > **Dashboards** > **Energy** > **Edit dashboard**" %}.
2. In the toolbar, select **Customize cards**.
3. In the **Customize energy** dialog, expand a section, such as **Overview**, **Electricity**, **Gas**, **Water**, **Heat**, or **Now**.
4. Turn the switch for each card on or off.
5. Select **Save**.

Your card selection applies to the Energy dashboard for the whole Home Assistant system, not only to your browser or user account. Cards that you keep visible continue to use the same energy data and date controls as before.

### Cards that are not available

Some cards in the **Customize energy** dialog might be unavailable. A card is unavailable when the energy source or device it needs is not configured. For example, a solar card needs a solar panel source.

To make an unavailable card available, add the matching source or device on the energy settings page. The dialog only shows sections that have at least one card available for your current energy configuration.

### Hidden dashboard tabs

If you hide every card in an Energy dashboard tab, Home Assistant hides that tab. Home Assistant keeps at least one tab available, so the dashboard does not become empty.

To show a hidden card or tab again, return to **Customize cards**, turn the card back on, and save your changes.

## Combining sources of the same type

If you have more than one source of the same type, like two grid tariffs, several solar panel arrays, or two water meters, the Energy dashboard can show them as one entry per type. For example, all your solar panels then show as one **Solar** series in the graphs. This only changes how the data is shown. Your energy configuration stays the same.

To combine sources of the same type:

1. Open the {% my energy title="Energy dashboard" %} and go to the **Electricity**, **Gas**, **Water**, or **Heat** tab.
2. In the date picker at the bottom of the page, select **Menu** {% icon "mdi:dots-vertical" %} > **Combine sources**.

To show each source on its own again, select **Combine sources** again.

The **Combine sources** option is only shown on a tab where at least one source type has two or more sources. A type with a single source always looks the same. Home Assistant remembers your choice in your browser and applies it to the **Electricity**, **Gas**, **Water**, and **Heat** tabs. The **Summary** tab always combines sources, so the option is not shown there.
