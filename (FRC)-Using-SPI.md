Overview:
  * The RoboRio 2.0 supports up to 4 devices using a chip select line to choose which device to communicate with.
  * 3 wires are required for one-way communication, 4 for two-way communication.
    * A clock select line which both selects a device and indicates the transmission of the first bit
    * A clock line synchronizes the transfer of data
    * Possibly a **COPI** - "Controller Out Peripheral In" line (synonymous and preferred to **MOSI** - "Master Out Slave In")
    * Possibly a **CIPO** - "Controller In Peripheral Out" line (synonymous and preferred to **MISO** - "Master In Slave Out")
      * The STEM community has widely discontinued the use of master/slave terminology.  Many terms across the industry have changed as a result.
 
Hardware details:
  * RoboRio
     * The maximum length for SPI wiring is [2.0 m (6.56 ft)](https://www.ni.com/docs/en-US/bundle/roborio-20-umanual/page/umanual.html#GUID-0453ACEF-2F8D-4551-9A21-AB15FD461B42__GUID-5ADB8FA5-1A3C-43FA-A325-8FBBCFA22E5E)
     * CS<3..0> all have a [30K pullup resistor to 3.3V](https://www.ni.com/docs/en-US/bundle/roborio-20-umanual/page/umanual.html#GUID-74E7C894-7034-4A4E-AAD2-5C209D95C8FF__GUID-DC6B76B3-80B2-42C5-B24A-BF2A070CAA19) 
     * SCLK, COPI, CIPO have a [40K Ohm pulldown resistor to GND](https://www.ni.com/docs/en-US/bundle/roborio-20-umanual/page/umanual.html#GUID-74E7C894-7034-4A4E-AAD2-5C209D95C8FF__GUID-DC6B76B3-80B2-42C5-B24A-BF2A070CAA19)
     * [CIPO logic levels](https://docs.wpilib.org/en/stable/docs/hardware/sensors/digital-inputs-hardware.html#id1)
       * 0.0V - 0.8V = low
       * 2.0V - 5.0V = high 