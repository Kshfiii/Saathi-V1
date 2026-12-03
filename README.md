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



## Bill of Materials
| Component | Quantity | Est. Cost (USD) | Purchase Links | 
| :--- | :---: | :--- | :--- | 
| **3.7V 70mAh Li-ion Battery** | 3 | $0.43 | [Link](digilog.pk/products/3-7v-70mah-lithium-ion-li-ion-battery-in-pakistan?pr_prod_strat=e5_desc&pr_rec_id=86baca208&pr_rec_pid=8191791923478&pr_ref_pid=9815482466582&pr_request_id=68bb1515-9f5c-4b8c-a654-3664b3617b72-1795963580&pr_seq=uniform) | 
| **ESP32-wroom-32U** | 3 | $3.47 | [Link](https://digilog.pk/products/esp32-wroom-32u-4mb-8mb-16mb)|
| **Flexible Antenna** | 5 | $1.01 | [Link](https://www.aliexpress.com/item/1005003020115790.html?spm=a2g0o.cart.0.0.235338daEEk6uW&mp=1&pdp_npi=6%40dis%21PKR%21PKR+1567.42%21PKR+1395.12%21%21PKR+1395.12%21%21%21%40212a6e2917959642666424645e1eb4%2112000023272348788%21ct%21PK%213505987984%21%211%210%21)| 
| **DW01A IC** | 50/lot | $2.92 | [Link](https://www.aliexpress.com/item/1005008626342372.html?spm=a2g0o.productlist.main.1.6e595bfdaDxOLc&algo_pvid=43070eed-a564-43c8-a630-57f64fb08527&algo_exp_id=43070eed-a564-43c8-a630-57f64fb08527-0&pdp_ext_f=%7B%22order%22%3A%22109%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21PKR%21908.39%21836.81%21%21%2119.29%2117.77%21%4021015b7d17962248633176205e0e77%2112000046008255589%21sea%21PK%213505987984%21X%211%210%21n_tag%3A-29919%3Bd%3A2bc711c5%3Bm03_new_user%3A-29895&curPageLogUid=fdaTLOnrWzTr&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005008626342372%7C_p_origin_prod%3A)| 
| **AP2112K-3.3** | 10/lot | $2.51 | [Link](https://www.aliexpress.com/item/32998839398.html?spm=a2g0o.productlist.0.0.22a51dc8eE4cEn&mp=1&pdp_npi=6%40dis%21PKR%21PKR+857.08%21PKR+788.01%21%21PKR+788.01%21%21%21%40212e377f17962247602001029e0e40%2166991184963%21ct%21PK%213505987984%21%212%210%21)| 
| **TP4056 IC** | 100/lot | $4.59 | [Link](https://www.aliexpress.com/item/1005006520142503.html?spm=a2g0o.productlist.0.0.548a6cc3kTOPQ1&mp=1&pdp_npi=6%40dis%21USD%21USD+11.09%21USD+4.59%21%21USD+4.59%21%21%21%40210159d417962269707933070e0f4b%2112000037514108642%21ct%21PK%213505987984%21%211%210%21)| 
| **FS8205A** | 50/lot | $$2.43 | [Link](https://www.aliexpress.com/item/1005003032871191.html?spm=a2g0o.productlist.main.3.548a6cc3kTOPQ1&algo_pvid=4ce00837-3fad-4076-aa0b-110a3939d493&algo_exp_id=4ce00837-3fad-4076-aa0b-110a3939d493-2&pdp_ext_f=%7B%22order%22%3A%2277%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%212.17%212.06%21%21%212.17%212.06%21%402101528c17962269692353103e11ca%2112000023344386707%21sea%21PK%213505987984%21X%211%210%21n_tag%3A-29919%3Bd%3A2bc711c5%3Bm03_new_user%3A-29895&curPageLogUid=1VXYm9fXnJvE&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005003032871191%7C_p_origin_prod%3A)| 
| **Capicitors** | 100 | 1.10 | [Link](https://instock.pk/0-1-uf-50v-smd-capacitor.html) | 
| **Resistors** | 10 | 1.81 | [Link](https://ewall.com.pk/product_view/k-package-size-1206-smd-resistor5-pcs-packet/1220)| 
| **Hot Air Gun** | 1 | 18.06 | [](https://lsttool.com/product/kada-887ds-hot-air-gun-rework-station-with-led-display-adjustable-temperature-portable-heat-gun/) |
| **PCB + Shipping** | 2| $5.00 + 36.00 | [Link](jlcpcb.com)| 
| **Miscellaneous** | - | $10.00 | [Link](aliexpress.com)| 
| **Total Build Cost:** |  | **~$97.50** |


