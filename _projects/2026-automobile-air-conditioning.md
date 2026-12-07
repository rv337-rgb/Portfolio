---
layout: project
title: Automobile Air Conditioning System
description: What changes when a car's A/C is converted from R-134a to R-1234yf, worked out from the vapor-compression cycle.
technologies:
  - Thermodynamics
  - Vapor-compression cycle
  - R-1234yf
featured: true
image: /assets/images/ac-cycle.svg
imagealt: Schematic of a vapor-compression cycle for R-1234yf with a compressor, condenser at 50 °C, expansion valve and evaporator at 5 °C, and the four state points labeled with their enthalpies
---

## The question

Car air conditioners have moved from R-134a to R-1234yf, a refrigerant with a far
lower global warming potential. For a thermodynamics project in MAE 2210, I analyzed
what that swap does to a system that was sized for R-134a: same cooling load, same
operating temperatures, different fluid.

## Setup

I modeled the system as a vapor-compression cycle with these conditions:

| | |
|---|---|
| Cooling load | 6.50 kW |
| Evaporator temperature | 5 °C |
| Condenser temperature | 50 °C |
| Compressor isentropic efficiency | 75% |
| Compressor inlet (state 1) | Saturated vapor |
| Condenser outlet (state 3) | Saturated liquid |
| Expansion valve | Throttling, constant enthalpy |

## Method

**Pressures.** The evaporator and condenser run at the saturation pressures for
5 °C and 50 °C: 3.731 bar and 13.023 bar absolute, a pressure ratio of 3.491.

**State 1 and state 3** come straight from the saturation tables: saturated vapor
at 5 °C and saturated liquid at 50 °C.

**State 4.** The expansion valve is a throttle, so h<sub>4</sub> = h<sub>3</sub>.
The quality follows from the saturation properties at 5 °C:

x<sub>4</sub> = (h<sub>4</sub> − h<sub>f</sub>) / (h<sub>g</sub> − h<sub>f</sub>) = (269.85 − 206.51) / (366.52 − 206.51) = 0.3959

**State 2s.** An ideal compressor would hold entropy constant, so
s<sub>2s</sub> = s<sub>1</sub> = 1.5987 kJ/(kg·K). At 50 °C that value falls between
s<sub>f</sub> and s<sub>g</sub>, which means the isentropic outlet state is inside
the saturation dome rather than superheated. Its quality is 0.9722 and its enthalpy
is 388.59 kJ/kg.

**State 2.** The real compressor needs more work than the ideal one. From the
definition of isentropic efficiency:

h<sub>2</sub> = h<sub>1</sub> + (h<sub>2s</sub> − h<sub>1</sub>) / η<sub>c</sub> = 366.52 + (388.59 − 366.52) / 0.75 = 395.94 kJ/kg

That is above h<sub>g</sub> at 50 °C, so the actual outlet is superheated vapor.

### R-1234yf state table

| State | Pressure (bar abs) | Condition | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) | Quality |
|---|---|---|---|---|---|---|
| 1 | 3.731 | Saturated vapor at 5 °C | 366.52 | 1.5987 | 0.048235 | – |
| 2s | 13.023 | Two-phase mixture at 50 °C | 388.59 | 1.5987 | – | 0.9722 |
| 2 | 13.023 | Superheated vapor | 395.94 | – | – | – |
| 3 | 13.023 | Saturated liquid at 50 °C | 269.85 | – | – | – |
| 4 | 3.731 | Two-phase mixture at 5 °C | 269.85 | – | – | 0.3959 |

## System performance with R-1234yf

| Quantity | How | Result |
|---|---|---|
| Refrigeration effect | h<sub>1</sub> − h<sub>4</sub> | 96.67 kJ/kg |
| Refrigerant mass flow | Cooling load / refrigeration effect | 0.06724 kg/s |
| Compressor power | ṁ (h<sub>2</sub> − h<sub>1</sub>) | 1.978 kW |
| Cooling COP | Cooling load / compressor power | 3.285 |
| Condenser heat rejection | Cooling load + compressor power | 8.478 kW |
| Compressor inlet volume flow | ṁ v<sub>1</sub> | 11.68 m³/h |

## R-134a versus R-1234yf

| Quantity | R-134a baseline | R-1234yf | Change |
|---|---|---|---|
| Evaporator pressure (bar abs) | 3.626 | 3.731 | +2.9% |
| Condenser pressure (bar abs) | 13.189 | 13.023 | −1.3% |
| Pressure ratio | 3.64 | 3.491 | −4.1% |
| Refrigeration effect (kJ/kg) | 129.2 | 96.67 | −25.2% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.6% |
| Compressor power (kW) | 1.79 | 1.978 | +10.5% |
| Cooling COP | 3.63 | 3.285 | −9.5% |
| Condenser heat rejection (kW) | 8.29 | 8.478 | +2.3% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.68 | +14.6% |

## What the conversion costs

R-1234yf absorbs less heat per kilogram in this cycle, so the system needs about
34% more refrigerant flow to provide the same cooling. The compressor inlet volume
flow also goes up by about 15%, meaning the compressor needs roughly 15% more
displacement if its speed stays the same. It uses about 11% more power, and the
COP drops from 3.63 to 3.29, while the condenser has to reject slightly more heat.
The expansion valve would need to handle the higher refrigerant flow and the
changed pressures.

The operating pressures barely move, which is what makes R-1234yf a practical
replacement: the same hardware layout works. The price is in the compressor and
in efficiency, not in the pressure rating of the system.
