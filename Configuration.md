## Basic setup
You need to expose the devices via [TapHome cloud api](https://taphome.com/en/support/601227274).
To add the Cloud API interface in TapHome app you have to go in
_Settings -> Shared devices -> Add new interface -> Cloud API_.

Then choose the devices you want to expose to Home Assistant using the _Add device_ option.

Every exposed device has a numeric id, you have to take these ids, the authorization token at top of the screen and insert in Home Assistant integration configuration file as show below. **Do not share your token anywhere!**


```yaml
taphome:
  language: en
  cores:
    - token: 00000000-0000-0000-0000-000000000000
```
[List of supported languages](https://github.com/martindybal/taphome-homeassistant/tree/production/translations). Feel free to add your own :-). English is default language.

## Switches
Switches can be add like this:
```yaml
taphome:
  cores:
    - token: 00000000-0000-0000-0000-000000000000
      switches:
        - 6
        - 7
```

## Lights
Lights (switch, dimmable or RGB) can be add like this:
```yaml
taphome:
  cores:
    - token: 00000000-0000-0000-0000-000000000000
      lights:
        - 1
        - 2
        - 5
```

## Covers
Blinds, shades or garage doors can be add like this:
```yaml
taphome:
  cores:
    - token: 00000000-0000-0000-0000-000000000000
      covers:
        - 3
        - 4
```

## Climates
Thermostats can be add like this:
```yaml
taphome:
  cores:
    - token: 00000000-0000-0000-0000-000000000000
      climates:
        - 8
        - 9
        - 10
```
You can also use HVAC control. You can `mode`, `heat` or `cool`. Where `heat` or `cool` is switch which turn heating/cooling turn off and on. A `mode` is multivalue switch 
| Value| Mode|
| ------------: |:-------------|
| 0      | Off |
| 1      | Heating|
| 2      | Cooling|
| 3      | Heating & Cooling|

```yaml
taphome:
  cores:
    - token: 00000000-0000-0000-0000-000000000000
      climates:
        - thermostat: 8
          cool: 11
        - thermostat: 9
          heat: 12
        - thermostat: 10
          mode: 13
```

## Sensors
There is two type of sensors. A sensor is a read-only entity that provides some information. A binary sensor is a sensor that can only have two states (1/0). TapHome variable can be use as sensor or binary sensor.
```yaml
taphome:
  cores:
    - token: 00000000-0000-0000-0000-000000000000
      sensors:
        - 8
      binary_sensors:
        - 18
```

## Multiple core units
You can use multiple TapHome core units in your installation. In these cases you can use config like this:

```yaml
taphome:
  cores:
    - token: 00000000-0000-0000-0000-000000000000
      lights:
        - 1
        - 2
    - token: 00000000-0000-0000-0000-000000000000
      lights:
        - 1
      covers:
        - 6
```

## Sample configuration
```yaml
taphome:
  cores:
    - token: 00000000-0000-0000-0000-000000000000
      lights:
        - 1
      covers:
        - 3
      climates:
        - thermostat: 14
          mode: 13
      switches:
        - 13
      sensors:
        - 8
      binary_sensors:
        - 18
```