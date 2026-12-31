---
title: Energy
slug: energy
sidebar_position: 5
tags: [energy, meters, consumption]
---

The **Energy** page shows the consumption of all your energy meters in one place — per hour, per day and per month,
with the cost at your price per kWh, the current power and each meter's share.

## Which meters count

- The energy sensors of devices recognized by [automatic device discovery](../devices/automatic-discovery.md) —
  Shelly, Tasmota, zigbee2mqtt and others.
- **Every datastream in Wh, kWh or MWh** — from your own devices, Modbus or OPC UA meters, or LoRaWAN sensors.

Meters are cumulative counters: consumption is the **sum of increases** between readings. A meter that drops below
half its previous reading is taken as reset, and its new reading counts. Readings of a faulty sensor are left out.

Since 0.99.0 energy that flowed **while a meter gave no readings** (for a whole hour, day or month of the chart, or
longer) is part of the total, but of no bar: nobody knows in which hours or days it flowed. Below the chart the page names
the meter, the energy and the time, and also how many readings of a faulty sensor were left out.

## What the page shows

- Consumption per **hour** (one day), per **day** (a week or a month) or per **month** (a year), in your
  organization's time zone. When the clocks go back, the day has 25 bars.
- The **cost** at your price per kWh. It is computed from the exact consumption, so a day costs the same whether you look
  at its hours or at the month. When more is paid for the produced energy than the consumed one costs, it is negative.
- The **current power** — the sum of all power sensors.
- Each meter's **share** of the total.
- **Production** (for example solar panels) in green, with the price paid for produced energy.

![The Energy page for one week: consumption, production, cost and current power, daily bars of consumption in red and production in green, and the table By meter with each meter's kWh and share](img/energy-week.webp)

*Energy for one week.*

![The Energy page for a year: monthly bars of consumption and production and the share of each meter](img/energy-year.webp)

*The same page for a year.*

![The Energy page on a phone: the Day, Week, Month and Year switch, the consumption, production, cost and power tiles and the monthly bars](img/energy-phone.webp)

*The Energy page on a phone.*

## Settings

*Energy → Settings*:

- **Price per kWh** and the currency; the price paid for produced energy.
- Each meter's **role**: consumption, production, or not counted.
- **Count only the meters set here**: a meter added later is not counted until it gets a role.
- A device with several energy sensors (Tasmota reports Total, Today and Yesterday) counts only the one named
  *total* unless you choose otherwise.

![The Energy settings dialog with price per kWh, currency, the price paid for produced energy, the list of meters with their role, and a reason](img/energy-settings.webp)

## More than the overview

- Monthly consumption of each meter, meter readings for accounting and the hourly load of a day are
  [period tables](../dashboards/period-tables.md) with Excel, CSV and PDF export.
- Charts and gauges of power and consumption go on any [dashboard](../dashboards/widgets.md).
- Alarm rules and flows react to consumption like to any other value — see [Automation](../automation/index.md).
- [PDF reports and exports](pdf-and-exports.md) turn the data into documents and files.
