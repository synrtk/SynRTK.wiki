SYN-RTK (Synerex-RTK)
# 1. Run the App
![image](https://github.com/synrtk/SynRTK/assets/149472847/614deb83-0876-4668-a601-99698647bc4a)  
Allow all permission requests after execution  

![image](https://github.com/synrtk/SynRTK/assets/149472847/b6f64ca4-8273-4d2e-8d1a-59c3391174c5)|![image](https://github.com/synrtk/SynRTK/assets/149472847/0f4115b0-88f8-446f-8f0a-da95b43fd6a8)|![image](https://github.com/synrtk/SynRTK/assets/149472847/69acbbca-cf55-4a73-9125-571b11476281)|
---|---|---|

# 2. Setting options  
## 2.1 Home Screen - Options Settings
![image](https://github.com/synrtk/SynRTK/assets/149472847/ef8655cf-ae60-4b71-a306-e3eba93ef973)

|Option|Value|Description|
|------|---|---|
|Status|ON/OFF|Broadcasts connection status to NTRIP server via USB or Bluetooth|
|Position|ON/OFF|Broadcasts location information obtained by receiving satellite signals|
|NMEA|ON/OFF|Broadcasts NMEA data for satellite signals |
|Connect at running SynRTK|ON/OFF| When running the app, connect with existing connection information|
|Connect at plugging USB in|ON/OFF| When you plug in the USB, it connects to the device. |
|Move back|ON/OFF|Once connected to NTRIP, hide the SynRTK app with Back|
|Position Log|String|Show location information|
|NMEA Log|String|Show NMEA data log|

## 2.1.1 NTRIP Server Configuration
### Use the NTRIP Account built into the SynRTK terminal or use an external NTRIP Account

![image](https://github.com/synrtk/SynRTK/assets/149472847/043ef82f-a79c-4c77-bad1-b36c2da87000)|![image](https://github.com/synrtk/SynRTK/assets/149472847/baa21ae1-bd4d-49e9-9cd3-81eb3f165da9)|![image](https://github.com/synrtk/SynRTK/assets/149472847/ad0a9724-20c4-4f9b-9362-1452a023a92d)
---|---|---|

## 2.2 Satellite screen - Satellite signal strength/position display
![image](https://github.com/synrtk/SynRTK/assets/149472847/c67f68fb-1603-4de8-ada0-5212f935da5a)

|field|description|
|------|---|
|S. Used|Number of satellites used|
|PDOP|Position dilution of precision|
|HDOP|Horizontal dilution of precision|
|VDOP|Vertical dilution of precision|

|DOP value|description|
|------|---|
|<1|Ideal|
|1-2|Excellent|
|2-5|Good|
|5-10|Moderate|
|10-20|Fair|
|>20|Poor|

Reference https://en.wikipedia.org/wiki/Dilution_of_precision_(navigation))


# 3. Connect to SynRTK terminal
## 3.1 Connect via USB (Option 1)
Connecting tablet and SynRTK terminal via USB (USB-C to USB-C)  

### 3.1.1 Select "Allow" for permission request when connecting, and do not check Always Allow

![image](https://github.com/synrtk/SynRTK/assets/149472847/4b917de1-c699-40bc-9fb1-b5e7c6d5e520)


### 3.1.2 Click USB -> Connect button -> Check Connected
When the connection is complete, the top USB indicator turns green.
Blue flashing when data is received

![3 1 2](https://github.com/synrtk/SynRTK/assets/149472847/0e6b0370-2583-4814-b4dd-7b4fd4f7a128)|![image](https://github.com/synrtk/SynRTK/assets/149472847/2dd6369e-58ba-428a-99ff-151c43ce97b9)|![image](https://github.com/synrtk/SynRTK/assets/149472847/57647ce5-2d7a-4cc8-b440-5e94dd5a4743)|  
---|---|---|

## 3.2 Connect via Bluetooth (Option 2)
Connecting a tablet to a SynRTK terminal via Bluetooth

### 3.2.1 SynRTK Terminal Bluetooth Pairing
When connecting for the first time, first pair the SynRTK terminal to the tablet. 
Click Bluetooth and then click Open in Bluetooth settings to proceed
(or proceed with pairing directly in the Bluetooth settings of the Android device).

![image](https://github.com/synrtk/SynRTK/assets/149472847/7541d4b0-8ace-4304-973f-f0e6638805fa)|![image](https://github.com/synrtk/SynRTK/assets/149472847/ea33fa93-d82f-4de7-b94a-42284618c3fe)|![image](https://github.com/synrtk/SynRTK/assets/149472847/c3f965d3-97f9-47d9-bc2d-c1bc7f716663)|
---|---|---|

### 3.2.2 Click Bluetooth -> Connect button -> Check Connected  
When the connection is complete, the top Bluetooth icon turns green.  
Blue flashing when data is received

![image](https://github.com/synrtk/SynRTK/assets/149472847/b8ceb7ad-d8f6-4b2c-ae10-ffae866f51a4)|![image](https://github.com/synrtk/SynRTK/assets/149472847/88245b94-6ea1-45cf-9b0c-9094f17b437b)|
---|---|
