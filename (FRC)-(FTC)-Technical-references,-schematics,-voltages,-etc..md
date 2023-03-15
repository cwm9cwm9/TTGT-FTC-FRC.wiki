RoboRio 2.0:
* Specifications (must download as PDF) - https://www.ni.com/docs/en-US/bundle/roborio-20-specs/page/specifications.html
  * Input and ouput pin voltage ranges (VIH, VIL, VOH, VOL)
* User Manual - https://www.ni.com/docs/en-US/bundle/roborio-20-umanual/page/umanual.html
  * [("Pinouts")](https://www.ni.com/docs/en-US/bundle/roborio-20-umanual/page/umanual.html#GUID-4D40D44E-7AAE-4968-B26C-41B3E9FC987A__GUID-3E530507-4DBF-42E7-8518-AC01F669B6AF) Pin signal names/description/direction and their ground references
  * [("Hardware block diagram")](https://www.ni.com/docs/en-US/bundle/roborio-20-umanual/page/umanual.html#GUID-979BA328-46B1-4EDD-93C3-E51672B08B92__GUID-3068AD90-A6F0-403D-9AA6-679FA3079215)
  * [("Interfaces")](https://www.ni.com/docs/en-US/bundle/roborio-20-umanual/page/umanual.html#GUID-74E7C894-7034-4A4E-AAD2-5C209D95C8FF__GUID-DC6B76B3-80B2-42C5-B24A-BF2A070CAA19) Pin voltages and pullup/pulldown resistor values

Arduino:
Each model uses a different processor and has a different schematic.  Luckily, this information is easy to Google.  For example:
* Uno R3
  * [Schematic](https://www.arduino.cc/en/uploads/Main/Arduino_Uno_Rev3-schematic.pdf)
  * [Processor data sheet](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf)
    * Pin voltages and pullup/pulldown resistor values: Section 28.2, DC Characteristics
