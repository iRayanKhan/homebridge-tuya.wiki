# Device Setup
> This page will detail how to get your deviceID(s), and key(s).


## Note: This method is currently broken. As of June 13th 2020 I have found a working method to get the ID, and key. I am publishing this guide for that method, which I will publish soon. 



## I.D/Key Retrieval)

1) Make sure you have [Homebridge](GitHub.com/homebridge/homebridge), and [this plugin](Github.com/iRayanKhan/homebridge-tuya) installed.

2) Add ALL your devices to the Smart Life App. Note: If you plan to add more devices, you can just repeat the steps, and add the ID/Key of the new device(s).

3) Ensure the Tuya app is closed. (Double tap home button/swipe up on home bar, and close the app)

4) Execute (Cmd will be added, today is June 13th 2020, so give me a bit please).  

5) Scan the QR code that the command outputs. Note: The default Camera app in iOS can scan QR codes! (iOS 12+)

6) Safari will warn you that the "site" is attempting to install a configuration profile, select yes. 

7) Follow this step on your iDevice's settings app: Settings > General > Profiles > (Tap the Profile) > Install

8) Follow this step on your iDevice's settings app: Settings > General > About > Certificate Trust Settings > Enable full trust for "NodeMITMProxyCA". 

9) Follow this step on your iDevice's settings app: Wi-Fi > Info/I button (for the network your devices are on) > Select Configure Proxy (Manual) > Fill in the info under the QR code, and keep the "Authentication" switch off.

10) Open the Tuya app, you should get the ID/Key(s). Write them down, you will be needing them obviously. 

11) Enter the ID/Keys in your config.json file.

12) Follow the Clean up instructions below:

## Cleanup Instructions:

1) Follow this step on your iDevice's settings app: Wi-Fi > Info/I button (for the network your devices are on) > Select Configure Proxy (OFF)

2) Follow this step on your iDevice's settings app: Settings > General > Profiles > (Tap the Profile) > select Remove Profile. 