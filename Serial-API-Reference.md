# Communicating with the Boltwood Cloud Sensor III
The Boltwood Cloud Sensor III will be discoverable as a serial port on your computer. All I/O is done in Poll/Response pairs.
All messages are ASCII-encoded strings and are newline terminated.

## Serial Port Setup
- baud_rate = 9600
- data_bits = 8
- parity    = NO
- stop_bits = 1
- flow_ctrl = DISABLED


## Requests
### Syntax
```regex
[GP] subsystem parameter (value)\n
```

- Arg1 (`[GP]`): "G" for parameter retrieval from the device, P for parameter setting
- Arg2 (`subsystem`): shorthand ID of subsystem or ASCOM interface to retrieve a parameter from (e.g. "OC" for Observing Conditions, "SM" for Safety Monitor, "DD" for Device Descriptor)
- Arg3 (`parameter`): ID of the parameter to access from the list below
- Arg4 (`(value)`): (optional) string-encoded value to set in a "P" message

### Examples

Get the value of the Observing Conditions 'cloudcover' parameter from the device.

**Note:** Line-feed characters will be denoted with `\n` in this guide. Your platform may denote them differently, but they are represented this way in the vast majority of programming environments. Please ensure you use the appropriate character sequence for your platform.

```text
G OC cloudcover\n
```

## Response 
### Syntax
```regex
[01] (result|error message)\n
```

- Arg1 (`[01]`): 0 denotes successful execution of the request, 1 represents an error in execution
- Arg2 (`(result|error message)`): (optional) will return string-encoded value as `result` when Arg1 is 0, and a human-readable error message when Arg1 is 1. Not present if the request was a "P" message, and the result was successful.

### Examples

Request:
```text
0 20.0
```

Response:
```text
1 Invalid argument: Parameter not supported
```

# Parameters

## Observing Conditions (OC)
- **averageperiod**: Returns the time period over which observations will be averaged
- **dewpoint**: Returns the atmospheric dew point at the observatory
- **humidity**: Returns the atmospheric humidity at the observatory
- **pressure**: Returns the atmospheric pressure at the observatory.
- **rainrate**: Returns the rain rate at the observatory.
- **skybrightness**: Returns the sky brightness at the observatory
- **skytemperature**: Returns the sky temperature at the observatory
- **temperature**: Returns the temperature at the observatory
- **windspeed**: Returns the wind speed at the observatory.
- **sensordescription**: Return a sensor description
- **timesincelastupdate**: Return the time since the sensor value was last updated
- **refresh**: Call to force a refresh of measured values

## Safety Monitor (SM)
* **issafe**: Returns whether the observing conditions meet safety conditions

## Device Descriptor (DD)
- **serial**: [READ ONLY] The device's serial number (e.g. 'BCS3S24010101')
- **fwrev**: [READ ONLY] The device's firmware revision (e.g. 'rev12')
- **sta_ip**: [READ ONLY] The device's Station IPv4 address if available (e.g. '192.168.0.100')
- **sta_ssid**: The device's Station SSID if set (e.g. 'MyWiFiSSID')
- **sta_pass**: [WRITE ONLY] The device's Station password 
- **ap_ssid**: [READ ONLY] The device's Access Point SSID

# I/O Examples
## Fetching device serial number
Request:
```text
G DD serial\n
```

Response:
```text
0 BCS322051101\n
```

## Setting the device's WiFi Station SSID and password
Request:
```text
P DD sta_ssid MyWiFiSSID\n
```
Response:
```text
0\n
```
Request:
```text
P DD sta_pass MyWiFiPassword\n
```
Response:
```text
0\n
```

**REBOOT THE UNIT**

## Retrieving the device's WiFi Station SSID:

Request:
```text
G DD sta_ssid
```
Response:
Request:
```text
0 MyWiFiSSID
```
## Fetching Sky Temperature
Request:
```text
G OC skytemperature
```
Response:
```text
0 20.0
```
Example: Setting a value
Request:
```text
P OC refresh 1
```
Response:
```text
0
```
## Sending an invalid message

Request:
```text
P OC skytemperature 0.0
```
Response:
```text`
1 Invalid Argument: Parameter is read-only
```
# Accessing Thresholds
Retrieve thresholds & safety triggers:
```text
G OC thresholds
```

Update thresholds & safety triggers:
```text
P OC threshold_values... safety_triggers...
```

Where you need to enter `threshold_values` (floating point), and `safety_triggers` (0 or 1) for each property below:

- **clearCloudy**: cloudy when (sky temp - ambient temp) > threshold [°C]
- **cloudyVeryCloudy**: vcloudy when (sky temp - ambient temp) > threshold [°C]
- **calmWindy**: windy when windspeed > threshold [km/h]
- **windyVeryWindy**: vwindy when windspeed > threshold [km/h]
- **darkLight**: light when brightness > threshold [%]
- **lightVeryLight**: vlight when brightness > threshold [%]
- **rainSensitivity**: rain hit when rain sensor duty cycle > threshold [N/A]
- **rainDpmThreshold**: raining/snowing when dpm > threshold [drops/min]
- **humidityLow**: low humidity when humidity < threshold [%]
- **humidityHigh**: high humidity when humidity > threshold [%]
- **pressureLow**: low pressure when pressure < threshold [k]
- **pressureHigh**: high humidity when pressure > threshold [k]
- **voltageLow**: low voltage when voltage < threshold [Volts]
- **voltageHigh**: high voltage when voltage > threshold [Volts]

**Note:** You must enter the threshold values as a group, followed by the safety trigger active values.

## Usage
Take the following threshold/safety trigger setup:

- **clearCloudy**
  - threshold=1.00
  - safety trigger: active
- **cloudyVeryCloudy**
  - threshold=2.00
  - safety trigger: inactive
- **calmWindy**
  - threshold=3.00
  - safety trigger: active
- **windyVeryWindy**
  - threshold=4.00
  - safety trigger: inactive
- **darkLight**
  - threshold=5.00
  - safety trigger: active
- **lightVeryLight**
  - threshold=6.00
  - safety trigger: inactive
- **rainSensitivity**
  - threshold=7.00
  - safety trigger: active
- **rainDpmThreshold**
  - threshold=8.00
  - safety trigger: inactive
- **humidityLow**
  - threshold=9.00
  - safety trigger: active
- **humidityHigh**
  - threshold=10.00
  - safety trigger: inactive
- **pressureLow**
  - threshold=11.00
  - safety trigger: active
- **pressureHigh**
  - threshold=12.00
  - safety trigger: inactive
- **voltageLow**
  - threshold=13.00
  - safety trigger: active
- **voltageHigh**
  - threshold=14.00
  - safety trigger: inactive

We would set these values as follows:
```text
P OC thresholds 1.00 2.00 3.00 4.00 5.00 6.00 7.00 8.00 9.00 10.00 11.00 12.00 13.00 14.00 1 0 1 0 1 0 1 0 1 0 1 0 1 0\n
```

# Accessing Engineering Data
Users seeking more fine-grain information from their sensor can access our Engineering Data interface. You can request that data using:
```text
G EN ALL
```

Successful requests contain the following values, in this order: 
- **windHotSensor**: in deg C
- **windColdSensor**: in deg C
- **windSpeed**: in km/h
- **pressure**: in hPa
- **pressureTemp**: Temperature measured by pressure sensor in deg C
- **ambientTemp**: Ambient temperature sensor measurement in deg C
- **voltage**: Power supply voltage in V
- **daylightSensor**: Relative daylight (%)
- **skyAmbientTemp**: Ambient temperature as measured by sky temperature sensor in deg C
- **skyTemp**: Sky temperature in deg C
- **caseTemp**: Case temperature of the BCSIII in deg C
- **rainRaw**: Instantaneous sample of rain sensor (large jumps = drop detected)
- **rainDpm**: Precipitation drops per minute
- **humidity**: Relative humidity (%)
- **humidityTemp**: Temperature as measured by humidity sensor
- **dewpoint**: deg C
- **condOvercast**: Condition: Overcast state: 2=vcloudy, 1=cloudy, 0=clear 
- **condWind**: Condition: Windy: 2=vwindy, 1=windy, 0=calm
- **condBrightness**: Condition: Brightness: 2=vlight, 1=light, 0=dark
- **condPrecip**: Condition: Precipitation: 2=snow,1=rain, 0=dry
- **condWeather**: Condition: Weather: 1=safe, 0=unsafe
- **condHumidity**: Condition: Humidity: 2=high, 1=normal, 0=low
- **condPressure**: Condition: Pressure: 2=high, 1=normal, 0=low
- **condVoltage**: Condition: Voltage: 2=high, 1=normal, 0=low

N.B. Condition flags are integer values, while all other measurements are reported as floating points.