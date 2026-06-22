# RT_Open_GPS_Board

This repo is a work in progress and is currently being updated.

Open source RTK GPS board for agricultural applications.  LC29HEA GNSS reciever, E22 -900m33s LoRa Radio, 1x RS232 Out, 1x RS232 In, 2x CAN Trasncievers.

All CAD files are available to manufacture boards on your own.  Cost per board is around $125 to have manufactured by JLCPCB.  Boards are capable of functioning as RTK base stations or mobile RTK recievers, depending on the firmware deployed.

<img width="911" height="785" alt="Screenshot 2026-06-21 211919" src="https://github.com/user-attachments/assets/204e29fb-03b9-434e-afb7-65ec670c5dd8" />


***To Manufacture with JLCPCB***

- Upload _KiCAD/JLCPCB_Outputs.zip_ which contains Gerber and Drill files.

**Set the following settings in the JLCPCB order form**

- _Base Material_ FR4
- _Layers_ 4
- _Dimensions_ 100 x 85
- _Thickness_ 1.6mm
-  _Material Type_ FR4 TG135
-  _Surface Finish_ ENIG _(HASL is probably fine, however I prefer HASL if doing offsite SMT assebmly)_
-  _Outer Copper Weight_ 1 oz
-  _Inner Copper Weight_ 0.5 oz
-  _Specify Stackup_ Yes **This is important for RF trace impedence matching**
-  _Layer Stackup_ JLC04161H-7628
-  _Impedence Control_ No Requirement
-  _Min Via Size_ 0.3mm/(0.4/0.45mm)
-  _Board Outline Tolerance_ - Regular
-  Default options for remainder

- Select PCB assembly unless you want to hand solder

- Upload _KiCAD/jlcpcb/production_files/BOM-RTK_GPS_Board_Rev0.csv_ and _KiCAD/jlcpcb/production_files/CPL-RTK_GPS_Board_Rev0.csv_ for bill of materials and component placement for assebmly.

This board has been tested to work with the Quectel YFNF915F3AM LoRa antenna and the Quectel YEGB001Q1A L1/L5 Active GNSS antenna.  However, any antenna which meets the IC specs should work fine
