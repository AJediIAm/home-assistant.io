---
title: "Home energy management"
description: "Home energy management gives you insight into the resources like electricity, gas, water, and heat. With this, you can make informed decisions and build automations to optimize for cost, sustainability, or both. It is a big part of the Open Home vision of privacy, choice, and sustainability. Your data and automations stay local and you are in control of your own home. Any meter, smart plug, solar inverter, or home battery that works with Home Assistant can feed the dashboard. You are not locked into one brand. See what you use, what you produce, and what it costs, day by day or year over year."
toc: false
---

Home Assistant's Energy dashboard is a preconfigured dashboard for tracking and visualizing information.
For each resource, you can track what you import from the grid, what you produce locally, what you store, and what you consume.
The energy management dashboard provides an out of the box solution for insight and basic metrics. 
It can be used as-is or fully customized to meet your needs. 

Home Assistant is open and works with hardware from many different brands, so you are not locked into one ecosystem.
Any energy monitor, smart plug, solar inverter, or utility meter that integrates with Home Assistant can feed data into the Energy dashboard.

{% my energy badge %}

The Energy dashboard follows your resources through your home.
You see what you draw from the grid and what you send back to it, how much your solar panels produce and how much of that you use yourself, how your home battery charges and discharges, and how much each individual device consumes.

<img src='/images/docs/energy/energy-overview.png' alt='Diagram of the resources that flow through a home: electricity, gas, heat, and water arriving from the grid, solar production, battery storage, and the devices that consume them.' style='border: 0;box-shadow: none;'>

## Resources

Home Assistant currently manages four resources, each with its own tab on the Energy dashboard:

- [Electricity](/docs/energy/electricity/) covers the electrical grid, solar production, battery storage, and downstream devices. See an example in the [demo](https://demo.home-assistant.io/#/energy/electricity).
- [Gas](/docs/energy/gas/) covers gas utilities and downstream devices. See an example in the [demo](https://demo.home-assistant.io/#/energy/gas).
- [Heat](/docs/energy/heat/) covers district heating and downstream devices.
- [Water](/docs/energy/water/) covers water utilities (cold and/or hot) and downstream devices. See an example in the [demo](https://demo.home-assistant.io/#/energy/water).

Cost tracking works the same way for all resources. 
The **Summary** tab brings them together for the period you select, so you can compare a cold week against a mild one across every resource at once.
See the [Summary tab](https://demo.home-assistant.io/#/energy/overview) and the [Now tab](https://demo.home-assistant.io/#/energy/now) in the demo.

The **Now** tab answers a different question.
The rest of the dashboard works with totals: how much you used in an hour, a day, or a month, and what it cost.
Those totals come from long-term statistics, which are recorded per hour.
The **Now** tab works with rates instead, such as the power flowing through your meter at this moment, or the water flowing through it per minute.
It describes the present instead of a period, so it sits on its own tab, with its own cards and its own sensors.

## Energy management

Energy management applies to every resource on the dashboard: electricity, gas, heat, and water.
For each one, you track how much comes into your home and what it costs.
Electricity is the common starting point, because most homes have an electricity meter, and it is often produced and stored at home.
The sections below use electricity to explain the concepts.

### Grid utilities

The grid connection is where a resource enters your home, and it is where the dashboard tracks cost.
A resource can have multiple sources, such as import and export, peak and off-peak, or heating and hot water.
Add the unit price and fixed costs, and Home Assistant shows where your money is spent (or earned).

For sources, sensors, tariffs, cost tracking, and hardware, see [Grid utilities](/docs/energy/grid-utilities/).
To find an integration for your meter or your energy prices, see [Meters & monitoring](/integrations/category/energy/meters_monitoring/) and [Energy prices](/integrations/category/energy/energy_prices/).

### Solar production

Solar panels produce energy you do not have to buy.
The dashboard shows what your panels produce and, optionally, a forecast from an integration such as [Forecast.Solar](/integrations/forecast_solar/).
Basic metrics show how much of your production you use yourself, and how self-sufficient your home is.

For hardware and setup steps, see [Solar panels](/docs/energy/solar-panels/).
To find an integration for your inverter, see [Solar & batteries](/integrations/category/energy/solar_batteries/).

### Home battery storage

A home battery stores electricity for later, so the energy your solar panels produce can supply your home in the evening.
Home Assistant shows where the stored energy comes from (solar or grid) and goes to (house or grid).

For hardware and setup steps, see [Home batteries](/docs/energy/battery/).
To find an integration for your battery, see [Solar & batteries](/integrations/category/energy/solar_batteries/).

### Downstream devices

Your grid connection, solar panels, and battery tell you how much came in.
Downstream devices tell you where it went.
If you have a meter that measures your whole home, add it as your home consumption.
Add a smart plug, a circuit monitor, or an appliance that reports its own consumption, and it gets its own place in the breakdown.
Whatever your devices do not account for is shown as untracked.

For hardware and setup steps, see [Downstream devices](/docs/energy/individual-devices/).
To find integrations for energy monitors and EV chargers, see [Meters & monitoring](/integrations/category/energy/meters_monitoring/) and [EV charging](/integrations/category/energy/ev_charging/).

## Customizing the Energy dashboard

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
