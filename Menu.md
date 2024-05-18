
![image](https://github.com/Albert634515/EnergyUse/assets/85439711/a6781343-ff9b-4824-917d-2d3c832e4f97)

Menu consist of the following options:
* File: Settings, Back-Up and restore, Import, Export, Maintenance
* Graph: Usage, compare, rates
* Reports: Settlement, rates report
* Info

# File - Settings

## General
General settings is the option in the application that can be found under 'File - General'.
Here you can set the general settings like directories, currency languages and colors.

![image](https://github.com/Albert634515/EnergyUse/assets/85439711/2a6b6646-fa36-4d2f-850e-29495c4969a7)

### Colors and layout
Set the colors and general layout of the program

### Chart
Set general chart colors, like background etc. but not the colors of bars and lines. Setting the colors of the bars and lines is done by change the individual settings of an energy type

### Data prediction
The program can try to predict the future of the energy use. This prediction can be influenced by setting the following settings:
* **Avg. correction percentage**, the future data is predicted by using the average of the data in the past. If something changes that can influence this, a correction can be set to correct this value. A change might be the purchase of a device that uses lots of energy or the purchase of solar panels that reduces the energy used.
* **Avg. correction percentage return**, this will correct the predicted data for energy that is produced, energy created by solar panels
* **Use all data for average** or **Calculate average from**, standard all available data is used to calculated the average to predict the future data.
If your situation changes and past data is no longer a good representation of the future data, a date can be set from which to calculate the average 

## Energy types
Energy types are the base items that are measured. 
Here you can add or remove energy types and set the colors per energy type as it should be shown in the graphs.
![image](https://github.com/Albert634515/EnergyUse/assets/85439711/a7edf398-a07b-4e4f-86eb-f48c467c04cf)

Settings you can set:
* Name: the name of the energy type
* Default type: is it the default type that should be selected
* Has normal and low: does the energy type have two tariffs during the day, a high more expensive tariff and a low cheaper tariff
* Has energy return: Is there a question of energy being generated in addition to being consumed (in case of solar panels)?

## Addresses
Energy use can be managed for multiple addresses. 

## Meters
Each energy use is usually measured by a meter. There can be more than one meter per address, but only one meter can be active at one time.
Each registered measurement is connected to a meter.

## Cost categories

## Tariff groups
Each tariff has a tariff group, to split the different types of cost associated with an energy type.

## Pre-defined periods
A pre-defined period is a period range that can be set and later used to easily identify a specific period, like the range for which a specific settlement is. A settlement is the period over which you will pay the energy which you use.

## Correction factors
For some energy types, energy provides calculate a correction for the loss of energy during transport.
For example, this is done for gas.
The correct factor set will be used in the calculation of the settlement.
![image](https://github.com/Albert634515/EnergyUse/assets/85439711/ec22c352-ccb3-4356-9761-5fc95f222d79)

## Netting

## Vat tariffs
Vat tariffs like any tariff can vary over time.
Here you can manage your vat tariffs and set them period.

## (Calculated) Unit price

## Payments
When paying for the energy in parts, these payments can be added here.
This is then used in the settlement overview, what is left to pay for that particular period.

