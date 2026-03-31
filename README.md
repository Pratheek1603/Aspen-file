# CO2 Capture using Amine-Based Absorption (Aspen Plus)

This project involves the simulation of a post-combustion CO2 capture process using monoethanolamine (MEA) as the solvent in Aspen Plus.

## Overview
The model represents a typical amine-based absorption system used for CO2 removal from flue gas streams. It includes an absorber column for CO2 capture and a stripper column for solvent regeneration, along with associated heat integration and recycle streams.

## Process Description
- The flue gas enters the absorber, where CO2 is absorbed into a lean MEA solution through chemical reactions.
- The CO2-rich amine stream is sent to a stripper for regeneration.
- A lean-rich heat exchanger is used to improve energy efficiency by recovering heat.
- In the stripper, CO2 is desorbed using thermal input, producing a concentrated CO2 stream.
- The regenerated lean amine is cooled and recycled back to the absorber.

## Simulation Details
- Software: Aspen Plus  
- Property method: ELECNRTL  
- Solvent: Monoethanolamine (MEA)  
- Simulation type: Steady-state  
- System: Single flowsheet (one-volume Aspen file)

## Results
- CO2 capture efficiency of approximately 90%  
- CO2 purity at stripper outlet in the range of 95–99%  
- Reboiler duty estimated between 3–4 GJ per ton of CO2  

## Analysis
The model was used to study the effect of operating parameters such as solvent flow rate, temperature, and number of stages on overall performance. Trade-offs between capture efficiency and energy consumption were evaluated, and heat integration was incorporated to improve process efficiency.

## Files
- Aspen Plus simulation file (.bkp / .apw)

## Remarks
This work demonstrates the use of process simulation and thermodynamic modeling in designing and analyzing an industrially relevant carbon capture system.
