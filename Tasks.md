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

### Fuel Tank

Fuel tank widgets gradually deplete fuel and can be refilled using pumps. Fuel tank widgets are [configurable](https://github.com/dicelab-rhul/ICU/wiki/Configuration). 

* unique ID: `FuelTank:A`, `FuelTank:B`,`FuelTank:C`, `FuelTank:D`, `FuelTank:E`, `FuelTank:F`.
* clickable: `False`

### Pump

Pumps widgets transfer fuel between tanks. Pump widgets are [configurable](https://github.com/dicelab-rhul/ICU/wiki/Configuration). The pump `Pump<ij>` will move fuel from `FuelTank<i>` to `FuelTank<j>`. Pumps may fail, preventing fuel from being transferred.

* unique ID: `Pump:AB`,`Pump:BA`,`Pump:EC`,`Pump:CA`,`Pump:EA`,`Pump:FD`,`Pump:DB`,`Pump:FB`,
* clickable: `True`

## Tracking

The user is tasked with keeping the target (1) in the central box (2) using the keyboard or joy stick. 

### Target

Moves around the tracking plane. The target widget is [configurable](https://github.com/dicelab-rhul/ICU/wiki/Configuration). 

* unique ID: `Target:0`
* clickable: `False`


# TODO demo images