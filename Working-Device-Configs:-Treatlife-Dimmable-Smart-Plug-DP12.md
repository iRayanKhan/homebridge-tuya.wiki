Device Name: Treatlife Dimmable Smart Plug DP12

Device Type: SimpleDimmer

Plugin Version: 2.0.1

Link to buy: [Amazon](https://www.amazon.com/Version-Treatlife-Individual-Control-Compatible/dp/B098DX5T92/ref=sr_1_1_sspa?crid=13J76MIVO3TS5&keywords=Treatlife+Smart+Dimmer+Plug&qid=1644282647&s=industrial&sprefix=treatlife+smart+dimmer+plug%2Cindustrial%2C246&sr=1-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUE3SEZKM1laUE1aNjMmZW5jcnlwdGVkSWQ9QTAyODE4NjQxU0wxMzZZU0pQOE5aJmVuY3J5cHRlZEFkSWQ9QTAzMTQ3ODFDQTFNQ05aR0JXRVQmd2lkZ2V0TmFtZT1zcF9hdGYmYWN0aW9uPWNsaWNrUmVkaXJlY3QmZG9Ob3RMb2dDbGljaz10cnVl)

Works for plug 1. Can't figure out how to get Plug 2 set up yet.

Config:
```json

             {
                "type": "SimpleDimmer",
                "name": "TreatLife Dimmer",
                "id": "ab123c45cde6fgh789",
                "key": "111a22b3333cd444",
                "manufacturer": "TreatLife",
                "model": "DP12",
                "dpPower": 1,
                "dpBrightness": 2,
                "scaleBrightness": 1000
            }

```

Here are the status codes from Tuya:

```json
      "status": [
        {
          "code": "switch_led_1",
          "value": true
        },
        {
          "code": "bright_value_1",
          "value": 528
        },
        {
          "code": "brightness_min_1",
          "value": 528
        },
        {
          "code": "led_type_1",
          "value": "led"
        },
        {
          "code": "countdown_1",
          "value": 0
        },
        {
          "code": "switch_led_2",
          "value": false
        },
        {
          "code": "bright_value_2",
          "value": 183
        },
        {
          "code": "brightness_min_2",
          "value": 183
        },
        {
          "code": "led_type_2",
          "value": "led"
        },
        {
          "code": "countdown_2",
          "value": 0
        },
        {
          "code": "light_mode",
          "value": "relay"
        }
      ],

```