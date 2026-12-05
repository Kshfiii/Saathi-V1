# Saathi-V1

<img width="1000" height="350" alt="Saathi banner" src="https://github.com/user-attachments/assets/9bce7dc7-3c2a-459b-8edf-bd358c48851f" />

A small, discreet panic button that can be worn as a necklace. 


## About

### Why I made this
Recently, I've been getting into a bunch of cabs to go around the city. While I haven't been in an unfortunate situation, I dont feel pariticularly comfortable given the amount of incidents that surface every other day about a women being harrassed or threatened. I went looking online for something to find a panic button, but I was shocked to see that there were no good options, especially none that I could easily access in case of danger. Since I knew hardware, I decided to make my own panic button, one that could be easily accessed and discreet enough to not escalate the situation. Saathi means companion in my native language, and since the device is meant to be there when no one else is, its a saathi :)

### The Device

Saathi is a bluetooth device that is meant to connect to your phone and send alerts when it is triggered. It has a small footprint, fitting inside a 5 cm<sup>3</sup>  cylindrical body. Saathi uses Bluetooth low energy (BLE) to sustain its battery for a long time, it remains in sleep mode until its triggered by the user, which makes it active and send a signal to the phone, further processing will be done by an application which is under development. The correct functioning of this device will entail that it sucessfully connects to bluetooth and can send a signal to the phone. 

<img width="500" alt="image" src="https://github.com/user-attachments/assets/ac113bf5-22c7-46e9-a2ab-8c40e8473ce6" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/0e2bfbb6-0d5d-4d36-9bb6-1a8dd0521958" />


### Schematics
<img width="2318" height="1606" alt="image" src="https://github.com/user-attachments/assets/a005a5cd-71f4-4d99-86cf-3f9549ac4fde" />


### PCB
<img width="2318" height="1606" alt="image" src="https://github.com/user-attachments/assets/94c89257-f46e-4719-bfac-d3d42e6457a3" />


## Components 
### Saathi uses:

- Tactile Switch - It's a trigger to send the message
- ESP32-wroom-32U module - This is the brain of the device, detects the button press, sends commands to phone
- External Antenna - Enables bluetooth communication 
- 3.7V 70mAh Li-ion Rechargeable Battery - Power the device
- 16-pin USB connector - It's used to communicate with esp32 to upload code and easily charge the device
- CP2102N-QFN24 UART bridge - The module can't communicate with the usb connector directly, so this acts like a bridge and helps upload code
- TP4056, FS8205A, DW01A - charging and protecting the battery from overcharging
- AP2112K-3.3 - Steps the battery voltage down to 3.3v to safely supply to Esp32

<img width="748" alt="image" src="https://github.com/user-attachments/assets/93550294-6e83-431a-afc4-65eaa4ab7b32" />




