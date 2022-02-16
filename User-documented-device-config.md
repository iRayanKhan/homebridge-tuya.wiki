Below is a list of configurations for devices by users of the plugin. Please follow the example template below, and include a link to the device. 


# Air Conditioner:



# Air Purifier



# Convector


# Dehumidifier


# Dimmer

## Simple Dimmer

**Treatlife Dimmable Smart Plug for Lamps**



Tested plugin version: ```2.0.1```

Tested by: [@benwtf](https://www.github.com/benwtf)

Link to buy: [Amazon](https://www.amazon.com/Treatlife-Dimmer-Halogen-Incandescent-Outlets/dp/B08LPYXK6L/ref=sr_1_2_sspa)

Working/non-working capabilities: On / off and dimming working. Timers and configuring dimming mode must be done from Tuya app.
- [X] On/Off
- [X] Dimming
- [ ] Timer (Use Tuya app)
- [ ] Dimming Config (Use Tuya app)

Config: 
```json
            {
                "type": "SimpleDimmer",
                "name": "Lamp",
                "id": "xxx",
                "key": "xxx",
                "manufacturer": "Treatlife",
                "model": "WiFi Smart Dimmer Plug",
                "scaleBrightness": 1000
            }
```

Schema/DP's:
```
```

# Fan


# Fan v2


# Garage


# Heater


# Lights

## Simple Light (No Color)


## TW Light (Tunable White Light)


**Treatlife Smart Tunable White Bulb**

Tested plugin version: ```2.0.1```

Tested by: [@benwtf](https://www.github.com/benwtf)

Link to buy: [Amazon](https://www.amazon.com/gp/product/B08J3X9XQ3)

Capabilities: 
- [X] - Adaptive Lighting
- [X] - Brightness
- [X] - Color Temperature 
- [ ] - Timer (Use Tuya app)

Config: 
```json
                {
                    "type": "TWLight",
                    "name": "Office Lamp",
                    "id": "xxx",
                    "key": "xxx",
                    "manufacturer": "Treatlife",
                    "model": "Smart Light Bulb",
                    "dpPower": 20,
                    "dpBrightness": 22,
                    "dpColorTemperature": 23,
                    "minWhiteColor": 154,
                    "maxWhiteColor": 370,
                    "scaleBrightness": 1000,
                    "scaleWhiteColor": 1000
                }
```

Schema/DP's:
```
```


## RGBTW Light (Red, Green, Blue, Tunable White Light)


**ChangM e16 Chandelier Bulb** 

Tested plugin version(s): ```(1.4.0 -> 2.0.1)```

Tested by: [@iRayanKhan](https://Github.com/iRayanKhan)

Link to buy: Amazon (removed)

Capabilities:
- [X] - Adaptive Lighting
- [X] - Brightness
- [X] - Color

Config: 
```json
                {
                    "name": "A Light",
                    "type": "RGBTWLight",
                    "manufacturer": "Rayan Khan",
                    "model": "OoogaBooga",
                    "id": "xx",
                    "key": "xx",
                    "scaleBrightness": 1000,
                    "dpPower": 20,
                    "dpMode": 21,
                    "dpBrightness": 22,
                    "dpColor": 24,
                    "colorFunction": "HSB"
                }
```

Schema/DP's:
```
```



# Oil Diffuser



# Outlet

**Treatlife Smart Plug**

Tested plugin version: ```2.0.1```

Tested by: [@benwtf](https://www.github.com/benwtf)

Link to buy: [Amazon](https://www.amazon.com/Treatlife-Programmable-Outlet-Compatible-Assistant/dp/B088PNCJFQ/ref=sr_1_1_sspa)

Capabilities:
- [X] On/Off
- [ ] Timers (Use Tuya app)

Config: 
```json

            {
                "type": "Outlet",
                "name": "Subwoofer",
                "id": "xxx",
                "key": "xxx",
                "manufacturer": "Treatlife",
                "model": "Smart WiFi Plug"
            }

```

Schema/DP's:
```
```



# Switch


# Thermostat

