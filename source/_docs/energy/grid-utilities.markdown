---
title: "Grid utilities and cost tracking"
description: "Learn how Home Assistant tracks the electricity, gas, heat, and water you get from a utility, and what they cost."
---

A grid utility delivers a resource to your home through a meter, and bills you for it.
Your connection to the electricity grid, your gas meter, your district heating meter, and your water meter are all grid utilities.
On the Energy dashboard, a grid utility is where a resource enters your home, and where Home Assistant tracks what it costs.

This page explains what all grid utilities have in common: sources, tariffs, and costs.
For the meter of a specific resource, see [Electricity](/docs/energy/electricity/), [Gas](/docs/energy/gas/), [Heat](/docs/energy/heat/), or [Water](/docs/energy/water/).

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

## Tracking costs

Home Assistant can calculate what each source costs.
You choose how under **Cost tracking**, when you add or edit a source on the {% my config_energy title="energy configuration page" %}.
The options are the same for every resource:

- **Do not track costs**: The source is shown without costs.
- **Use an entity tracking the total costs**: Select an entity that reports the total costs of this source. Use this when your provider or meter already calculates the costs for you.
- **Use an entity with current price**: Select an entity that reports the current price per unit. Use this when the price changes, for example with a dynamic tariff.
- **Use a static price**: Enter a fixed price per unit. Use this when you pay the same price all the time.

The unit of the price must match what your meter measures.
Use a price per energy unit, such as EUR/kWh, for a meter that measures energy, and a price per volume unit, such as EUR/m³, for a meter that measures volume.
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

To find an integration for your provider, see [Energy integrations](/integrations/#energy).
