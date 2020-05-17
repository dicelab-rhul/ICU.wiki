# Tasks

There are three main tasks in the ICU system: System Monitoring, Fuel Monitoring and Tracking.

## System Monitoring 

### Warning Light
Warning light widgets switch between on and off states. Warning Lights are [configurable](https://github.com/dicelab-rhul/ICU/wiki/Configuration). There are a total of two warning lights. 

* unique ID: `WarningLight:0`, `WarningLight:1`
* clickable: `True`

### Scale
Scale widgets consist of a slider that moves up and down, clicking on (1) will bring the slider to the center. Scale widgets are [configurable](https://github.com/dicelab-rhul/ICU/wiki/Configuration). 

* unique ID: `Scale<i>`, e.g. `Scale:0`, `Scale:1`, `Scale:2`, ... 
* clickable: `True`

## Fuel Monitoring

## Fuel Tank

Fuel tank widgets gradually deplete fuel and can be refilled using pumps. Fuel tank widgets are [configurable](https://github.com/dicelab-rhul/ICU/wiki/Configuration). 

* unique ID: `FuelTank:A`, `FuelTank:B`,`FuelTank:C`, `FuelTank:D`, `FuelTank:E`, `FuelTank:F`.
* clickable: `False`

## Pump

Pumps widgets transfer fuel between tanks. Pump widgets are [configurable](https://github.com/dicelab-rhul/ICU/wiki/Configuration). 

* unique ID: `Pump:AB`,`Pump:BA`,`Pump:EC`,`Pump:CA`,`Pump:EA`,`Pump:FD`,`Pump:DB`,`Pump:FB`,
* clickable: `True`

## Tracking

The user is tasked with keeping the target (1) in the central box (2) using the keyboard or joy stick. 

### Target

Moves around the tracking plane. The target widget is [configurable](https://github.com/dicelab-rhul/ICU/wiki/Configuration). 

'WarningLight:0',
 'Highlight:WarningLight:0',
 'WarningLight:1',
 'Highlight:WarningLight:1',

 'Highlight:SystemMonitorWidget',
 'Tracking:0',
 'Highlight:Tracking:0',
 'FuelTank:C',
 'Highlight:FuelTank:C',
 'FuelTank:E',
 'Highlight:FuelTank:E',
 'FuelTank:A',
 'Highlight:FuelTank:A',
 'Pump:EC',
 'Highlight:Pump:EC',
 'Pump:CA',
 'Highlight:Pump:CA',
 'Pump:EA',
 'Highlight:Pump:EA',
 'FuelTank:D',
 'Highlight:FuelTank:D',
 'FuelTank:F',
 'Highlight:FuelTank:F',
 'FuelTank:B',
 'Highlight:FuelTank:B',
 'Pump:FD',
 'Highlight:Pump:FD',
 'Pump:DB',
 'Highlight:Pump:DB',
 'Pump:FB',
 'Highlight:Pump:FB',
 'Pump:AB',
 'Highlight:Pump:AB',
 'Pump:BA',
 'Highlight:Pump:BA',
 'Overlay:0',
 'EyeTrackerStub'