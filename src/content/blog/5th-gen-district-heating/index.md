---
title: "One Shared Pipe for the Whole Street, and a Fuel Cell Behind It"
description: "Neighbors share heat through one lukewarm loop under the street, and each home keeps its own heat pump. A fuel-cell hub can add backup power and heat."
pubDate: 2026-12-12
heroImage: ./images/loop-flow.png
ideaId: 5th-gen-district-hc
cardVersion: "2.0.11"
tags: [energy, buildings, resilience]
patterns: [converge-on-proven, stabilize-across-systems, remove-single-points-of-failure]
evidence: test-specified
draft: false
---

*Every home keeps its own heat pump. Neighbors share the heat through one loop, and a small fuel-cell plant can add backup power and heat, plus summer cooling.*

On the coldest morning of the year, every house on the street turns up the heat in the same hour. That's a hard moment for a heat pump bolted to the side of a house. It has to pull warmth out of freezing air, and it works hardest for the least return.

A large British field trial put numbers on it. The median air-source heat pump delivered 2.80 units of heat for each unit of electricity over a season. On the coldest day, the median unit managed 2.44. So demand peaks at the same time the heat pumps lose efficiency.

Heating and cooling already make up about half of an American home's energy use. There's another way to feed those heat pumps, and it starts with neighbors sharing heat under the street.

## One lukewarm pipe, many heat pumps

Start with one loop of water running under the street, kept lukewarm, roughly 10 to 30 °C, close to the temperature of the ground around it. Engineers call it fifth-generation district heating and cooling. We'll call it the shared loop.

Every home still has its own heat pump. But instead of fighting January air, it draws from that lukewarm water. The climb from lukewarm to cozy is shorter than the climb from freezing, so each unit of electricity moves more heat. In summer the same heat pump runs backward and dumps heat into the loop instead of into hot outdoor air.

A home cooling its rooms, a grocery store, or a small data center pushes heat into the loop. A home heating its rooms can pull that heat right back out. Neighbors trade heat instead of throwing it away.

These loops already run. Stanford gets 88% of its campus heat from recovered waste heat. The Mijnwater grid in Heerlen, in the Netherlands, delivered heating and cooling at a system-wide 4.55 units for each unit of electricity in 2017/18. Three U.S. university ground-loop systems, which are campus systems rather than residential networks, report an average of 4.7. That is a campus ground-loop benchmark, not proven performance for a residential fifth-generation network.

Run the rough math. A heat pump working at that campus benchmark of 4.7 would use about 40% less electricity than one working at 2.80. That compares numbers from different countries and climates, so a real street has to show it.

![Diagram of a shared lukewarm loop under a street. Homes heating take heat out, homes and a business cooling put heat in, a borehole field anchors the loop to the ground, a daily buffer tank smooths swings, a dry cooler handles summer extremes, and a fuel-cell hub feeds power and heat. (AI-assisted diagram by Idea Shelf Labs)](./images/loop-flow.png)
*Homes and businesses trade heat through one lukewarm loop. Boreholes anchor it to the ground, and the hub adds power and recovered heat. Diagram by Idea Shelf Labs, made with AI tools.*

![Chart of heat-pump efficiency: air-source heat pumps in a UK field trial delivered 2.80 units of heat per unit of electricity over a season and 2.44 on the coldest day; three U.S. university ground-loop systems average 4.7. (AI-assisted chart by Idea Shelf Labs)](./images/efficiency.png)
*The 4.7 is a campus ground-loop benchmark, not proven performance for a residential network. Different countries and climates, so a real street has to confirm it. Chart by Idea Shelf Labs, made with AI tools.*

## The claim, in two parts

Here's what we think a pilot should show. A shared lukewarm loop, with each home's heat pump drawing on it, should beat both rivals on winter grid peaks and energy cost: an air-source heat pump on every home, and a ground-source heat pump with its own borehole at every home. And a fuel-cell hub at the center, feeding power and waste heat into that system, should add value on top.

Two parts, tested separately. The loop has to win on its own, and the hub has to earn its place on top of it.

## The fuel cell behind the loop

The shared loop is the infrastructure. The fuel-cell hub is the energy layer on top of it, and it has three jobs: electricity and recovered heat, summer cooling, and backup when the grid drops, if testing proves it. It's a small power plant on the corner that also makes hot water: a solid-oxide fuel cell running on pipeline gas, of the kind Bloom Energy sells as its Energy Server with heat capture. One unit makes 325 kilowatts of electricity, its net output at the unit, and an estimated 161 kilowatts of 100 °C hot water.

One 325-kilowatt unit covers only part of the neighborhood's cold-morning load, and the grid supplies the rest. After the loop pumps and other auxiliary loads, how much is left for the heat pumps is unknown.

The heat reaches the loop in stages, and hub water never mixes with loop water.
1. The fuel cell's heat capture makes the 100 °C hot water.
2. A first heat exchanger passes that heat into the hub's own sealed hot-water circuit.
3. In winter, a second heat exchanger passes the heat to the loop side without mixing the two waters, and a temperature-control station limits the supply so the loop stays inside its 10 to 30 °C band.

Why put a gas fuel cell behind a heat-pump neighborhood? It gives the street a second source of power and heat right where people live. And if the hub turns out to add nothing in the pilot, the test drops it and keeps the loop.

## How the hub decides when to run

The hub plans its output around expected electricity prices, heat and cooling demand, and its own start-up time, minimum load, and ramp limits. When grid power is cheaper, the heat pumps run on the grid and the hub holds at its minimum. When the hub's power plus its heat or cooling is cheaper, it ramps up. Burning gas part of the time is the deal, not the goal.

Those limits shape everything. Solid-oxide fuel cells run at 500 to 1,000 °C. They start slowly, and small units have reported cold starts of 2.5 to 20 hours. Every full shutdown wears them. So the hub never switches fully off. It turns down to a minimum and keeps itself hot. This model's minimum load and ramp rate are still open questions for the vendor, and the design waits for those answers.

So where's the switch point? It comes from the gas price, the fuel cell's efficiency, and the heat it recovers. At 2025 U.S. commercial gas prices, the hub beats the grid on fuel alone once grid power costs more than about 5.5 to 6.8 cents per kilowatt-hour. That's a fuel-only dispatch threshold that guides planning. It doesn't say the hub is profitable.

It is not the number that decides whether the hub pays for itself. Add the cost of buying and financing the fuel cell, maintenance, gas burned while idling, demand charges, and capacity payments, and you get the fully loaded break-even. Nobody knows that number yet. Only a pilot will show it.

Keep the waste heat in proportion. The loop's heat pumps already make heat cheaply, at about 4 to 5 units per unit of electricity, so the hub's recovered heat adds only about a tenth to its economics. Most of what the hub offers is its electricity, its summer cooling for nearby businesses, and its backup role.

Idling costs money too. In one worked example, with grid power at 4 cents, holding one unit at a low idle loses roughly $1.70 to $3.00 an hour in gas.

![Chart of when the hub's fuel beats grid power: below about 5.5 to 6.8 cents per kilowatt-hour of grid power, heat pumps run on the grid and the hub holds at minimum; above it, the hub ramps up. The fully loaded break-even, including the fuel cell's own cost, is unknown. (AI-assisted chart by Idea Shelf Labs)](./images/price-switch.png)
*On fuel alone, the hub beats grid power above about 5.5 to 6.8 cents per kilowatt-hour. The full break-even is still unknown. Chart by Idea Shelf Labs, made with AI tools.*

## Summer: heat becomes cooling

Feed July's hot water to an absorption chiller, which uses heat, not a big compressor, to make chilled water.

In this design, the chiller turns the hub's spare summer heat into chilled water at about 7 °C. That chilled water runs in its own separate circuit to the business anchor or nearby large buildings, not into the shared loop. As the engineers reason it, chilling a 25 °C loop with 7 °C water would waste the chiller's effort, and its rejected heat would still need somewhere to go. The chiller needs a dry cooler for its own rejected heat, surplus heat goes to a dry cooler too, and the hub turns down.

There's a real-world precedent. In 2005, Verizon installed seven 200-kilowatt fuel cells at its central office in Garden City, New York. A U.S. Department of Energy case study reported that their waste heat drove two 70-ton absorption chillers and supplied about a third of the building's cooling energy. In winter, the same heat covered about 75% of its space heating. Those were phosphoric-acid fuel cells, a different type from the hub, serving one building.

Absorption cooling has a limit. A single-stage chiller returns about 0.7 to 0.8 units of cooling for each unit of heat, and output may drop when the hot water is 100 °C. It also needs a steady cooling load to be worth running. So the first site needs a business with steady cooling demand.

![Diagram of hub heat flow: the fuel cell's heat capture makes 100 °C hot water, and a first heat exchanger passes it into the hub's sealed circuit. In winter a second heat exchanger passes the heat to the loop side without mixing, and a temperature-control station keeps the loop between 10 and 30 °C. In summer the heat drives an absorption chiller whose 7 °C chilled water runs in a separate commercial circuit to a business. Surplus heat goes to a dry cooler. (AI-assisted diagram by Idea Shelf Labs)](./images/hub-heat-flow.png)
*The hub's water never mixes with the loop's. Summer chilled water runs on its own commercial circuit. Diagram by Idea Shelf Labs, made with AI tools.*

## When the grid drops: backup power and heat

The hub can also keep power and heat flowing in an outage, if it passes one test. At commissioning, it has to prove it can start and run cut off from the grid, which running on gas alone doesn't prove.

The hub has a weak spot, though. It burns pipeline gas, and in February 2021 pipeline gas failed along with the grid. So the hub is a second source, not the spare tire.

The spare tire is stored fuel: a small compressed-gas store beside the hub that could carry one unit for hours, not days, if Bloom confirms the setup. Ordinary homes share one stored-fuel engine that runs the loop pumps, controls, and enough heat pumps to keep homes safe. That engine is a single point of failure, and even a well-kept emergency diesel generator is only about 80% reliable over two weeks, based on military data.

## Is lukewarm water safe?

It's a fair worry. Legionella bacteria grow in water between about 20 and 45 °C, and the warm half of the loop sits in that range by design.

But people catch Legionnaires' disease by breathing in contaminated droplets. A sealed pipe under the street makes no droplets. So the plan goes after the conditions the bacteria need: no spray, no stagnant branches, and a locked upper limit on the warm return.

By default, your tap water never touches the loop. Hot water for showers stays separate, stored at 60 °C or more. Each building gets a heat exchanger by default. Where the loop could freeze, it carries propylene glycol, never toxic ethylene glycol. Framingham, Massachusetts, is reported at 20 to 25%.

## Rivals, and how this fails

The toughest rival is the simplest. Put a good air-source heat pump on every home, upgrade the grid, and skip the loop. No drilling, no gas, no new utility.

The second rival is quieter and maybe stronger: a ground-source heat pump with its own borehole at each home. A University of Massachusetts simulation of ten neighborhoods found a shared loop cut daily transformer peaks by 40.6% on average against air-source heat pumps. But it credited most of that to ground-source efficiency, which a private borehole also gets. So the shared loop must win on what only sharing gives: the hub, heat trading, smaller combined peaks, and cost per home.

Cost is the hard part. Framingham is the first utility-operated geothermal network connecting an existing U.S. neighborhood. Reported costs for that first loop run from $22 million to $29.4 million, with building retrofits. That works out to roughly $157,000 to $235,000 per customer. The bills came in mixed. In the latest report, households that switched from gas paid nearly $13 a month more, after a very cold winter and with air conditioning added. An earlier profile said they saved about $16 a month. Households that switched from oil saved about $29 a month. Eversource plans to nearly double the loop's capacity, with construction expected in 2027. Elsewhere, National Grid canceled a Lowell, Massachusetts, pilot over cost per customer.

A new subdivision avoids the retrofit bill that dominated Framingham's price. We found no published new-build price.

Then there's the hub. Cheap grid power could hold it at minimum load for much of the year, burning gas at a loss before anyone counts the cost of the fuel cell itself. And we found no shared loop fed by a fuel-cell hub anywhere.

## How we'd know, and what to ask your town

The first test belongs in a new subdivision of 100 to 250 homes, plus businesses that can use power, heat, or cooling, such as a data center, a grocery cold store, or a light industrial park. Meter it for two full seasons.

The test compares four setups: the loop with the hub, the same loop without the hub, a ground-source heat pump at each home, priced against them, and matched air-source homes. The no-hub case is a modeled comparison, not a measured equivalent. The pilot meters hub electricity, hub heat, grid electricity, heat-pump electricity, loop temperatures, and borehole and buffer state separately. It feeds a calibrated hourly model of how the loop would run without the hub, and the preferred check is a comparable loop that has no hub. Before construction, the project team locks nine pass-fail numbers, five for the loop and four for the hub, and nobody moves them afterward.

The rule for the hub is simple. If the loop with the hub doesn't beat the modeled loop without it by more than the model's stated error, drop the hub and keep the loop. The same goes if the vendor can't supply hard data on this model's minimum load and heat output before design: the pilot goes ahead with the loop alone or another fuel-cell type.

If you live in a growing town, ask your builder or planning office whether a new subdivision could host a pilot like this. If you work at a town or utility, ask whether your next new neighborhood could be the test site. Massachusetts now lets gas companies sell networked geothermal heat, and Colorado requires its largest gas utilities to propose thermal-network pilots.

Just know what the test is up against. If a borehole under each house gets nearly the same cost and winter peak, the shared pipe has nothing left to sell.

## How we got these numbers

Measured or published: the UK field-trial efficiencies of 2.80 and 2.44; the U.S. campus average of 4.7; Stanford's 88%; Heerlen's 4.55; the fuel cell's 325 kilowatts, net at the unit, from the maker's datasheet; Verizon's results from a Department of Energy case study; the Framingham cost and bill figures as press reports of utility statements; and the generator reliability figure from a National Renewable Energy Laboratory report, based on military data.

Estimated from data: about 161 kilowatts of heat, a computed estimate from the datasheet's water flow and temperatures; the 5.5 to 6.8 cent fuel-only dispatch threshold, from 2025 U.S. commercial gas prices and the datasheet efficiency; heat at about a tenth of the hub's value; and Framingham's cost per customer, from reported cost and customer counts. The 40.6% peak cut comes from a simulation, not meters.

Assumptions: the 40% electricity saving compares numbers from different countries, so it's illustrative. The $1.70 to $3.00 idling loss uses an idle level borrowed from another fuel-cell model's figures and an example 4-cent grid price; neither is a figure for this model. The 2.5 to 20 hour cold starts were reported for small units. The three-stage heat path and the case against chilling the loop are engineering reasoning, not a tested design. The no-hub comparison is modeled. The compressed-gas ride-through is a catalog estimate that Bloom hasn't confirmed.

Read the full lab card: [5th-gen district heating and cooling](https://github.com/Idea-Shelf-Labs/idea-shelf/blob/main/cards/5th-gen-district-hc.md) on GitHub, with every figure, source and failure mode.

## Sources

- S1. Use of energy in homes (Energy Explained, citing RECS 2020). U.S. Energy Information Administration, 2023-12-18. https://www.eia.gov/EnergyExplained/use-of-energy/homes.php
- S5. Electrification of Heat: Interim Insights from Heat Pump Performance Data. Energy Systems Catapult, 2023-03. https://es.catapult.org.uk/wp-content/uploads/2023/03/EoH-Interim-Insights-from-Heat-Pump-Performance-Data-1.pdf
- S6. Cost and Performance Analysis for Five Existing Geothermal Heat Pump-Based District Energy Systems in the United States (NREL/TP-5700-86678). National Renewable Energy Laboratory, 2023-07. https://docs.nlr.gov/docs/fy23osti/86678.pdf
- S11. Case Study: Framingham, Massachusetts. Building Decarbonization Coalition, 2025. https://buildingdecarb.org/resource/case-study-framingham-massachusetts
- S12. Framingham networked-geothermal case profile (secondary; cites Eversource December 2025 webinar). Juniper Katz, Ph.D. (teaching site), 2026-03. https://www.juniperkatz.com/teaching/networked-geothermal-in-massachusetts/framingham/
- S14. Central Energy Facility (Stanford Energy System Innovations). Stanford University, 2026. https://sesi.stanford.edu/energy-systems/central-energy-facility
- S16. Energy Server with integrated Heat Capture datasheet. Bloom Energy, 2025. https://www.bloomenergy.com/wp-content/uploads/bloom-integrated-heat-capture-system-data-sheet.pdf
- S27. The February 2021 Cold Weather Outages in Texas and the South Central United States. FERC and NERC, 2021-11. https://www.ferc.gov/sites/default/files/2021-12/Cold%20Weather%20Report_%202021_120821.pdf
- S28. The Mijnwater 5GDHC Grid in Heerlen. Mijnwater / Construction21 hosted briefing, 2018. https://www.construction21.org/data/sources/users/33494/gdeca-info.pdf
- S42. Eversource will expand Framingham geothermal energy pilot. The Boston Globe, 2026-12-10. https://www.bostonglobe.com/2026/12/10/science/eversource-framingham-geothermal-energy-pilot/
- S43. First-of-a-kind geothermal heating network to expand in Framingham, Massachusetts. Canary Media, 2026-12-10. https://www.canarymedia.com/articles/geothermal/framingham-massachusetts-geothermal-heating-cooling-network-expansion
- S44. Acts of 2024, Chapter 239: An Act promoting a clean energy grid, advancing equity, and protecting ratepayers (section 47). Massachusetts General Court, 2024. https://malegislature.gov/Laws/SessionLaws/Acts/2024/Chapter239
- S45. HB23-1252 Thermal Energy (approved by the Governor May 11, 2023). Colorado General Assembly, 2023-05-11. https://leg.colorado.gov/bills/hb23-1252
- S46. Gas utility cancels networked geothermal pilot in Lowell. WBUR, 2025-02-06. https://www.wbur.org/news/2025/02/06/national-grid-cancels-networked-geothermal-lowell
- S48. Emergency Diesel Generator Reliability and Installation Energy Security (Marqusee, Ericson, Jenket), NREL/TP-5C00-76553. National Renewable Energy Laboratory, 2020-04. https://docs.nlr.gov/docs/fy20osti/76553.pdf
- S49. Competitive and Learned Online Algorithms for HVAC Demand Management in Thermal Networks (Lechowicz, Christianson, Hajiesmaili, Wierman, Shenoy), E-Energy '26. ACM; University of Massachusetts Amherst, 2026-06. https://lass.cs.umass.edu/papers/pdf/eenergy26-tandem.pdf
- S53. U.S. Price of Natural Gas Sold to Commercial Consumers (annual). U.S. Energy Information Administration, 2026-11-30. https://www.eia.gov/dnav/ng/hist/n3020us3a.htm
- S54. 1-10 kW Stationary Combined Heat and Power Systems Status and Technical Potential: Independent Review (NREL/BK-6A10-48265). National Renewable Energy Laboratory, for the U.S. Department of Energy, 2010-11. https://www.hydrogen.energy.gov/docs/hydrogenprogramlibraries/pdfs/48265.pdf
- S56. Combined Heat and Power Technology Fact Sheet Series: Absorption Chillers for CHP Systems (DOE/EE-1608). U.S. Department of Energy, 2017-05. https://www.energy.gov/sites/default/files/2017/06/f35/CHP-Absorption%20Chiller-compliant.pdf
- S57. Case Study: Fuel Cells Provide Combined Heat and Power at Verizon's Garden City Central Office. U.S. Department of Energy, 2011. https://www.energy.gov/sites/prod/files/2014/03/f10/fccs_verizon10.pdf
- S62. Framingham Geothermal Expansion (project page). Eversource, 2026. https://www.eversource.com/residential/save-money-energy/clean-energy-options/geothermal-energy/framingham-geothermal-expansion

Images: Idea Shelf Labs, CC BY 4.0, built from the lab card's figures.
