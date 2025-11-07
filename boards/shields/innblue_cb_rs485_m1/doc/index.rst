.. _innblue_cb_sm_rs485:

innblue CB RS485 M1 Shield
###############################################

innblue CarrierBoard RS485 M1 Shield
###############################################

Overview
********

The innblue CB RS485 M1 is a MicroMod Carrier Shield, inspired by Sparkfun
Micromod standard.

The shield can be used with single or dual carrier, it defined for the FIRST M2 connector.

The shiled includes Modbus / RS485 on the UART2 interface (micromod_2_uart).

.. figure:: img/innblue_cb_rs485_m1.png
   :align: center
   :alt: innblue CarrierBoard RS485 M1 Shield

   innblue CarrierBoard RS485 M1 Shield



Pins Assignment of innblue CarrierBoard RS485 M1 Shield
=======================================================

The CarrierBoard Shield uses a 76 pins M.2  KEY E connector.
The following table depicts the interfaces and pins supported:
by Zephyr:
+-----------------------+---------------------------------+
| Shield Connector Pin  | Function                        |
+=======================+=================================+
| micromod_1_uart alias | UART 1 (with CTS and RTS pins)  |
+-----------------------+---------------------------------+
| micromod_2_uart alias | UART 2                          |
+-----------------------+---------------------------------+
| micromod_0_i2c alias  | i2c 0                           |
+-----------------------+---------------------------------+
| micromod_1_i2c alias  | i2c 1                           |
+-----------------------+---------------------------------+
| micromod_0_spi alias  | SPI 0                           |
+-----------------------+---------------------------------+
| A0                    | Analog pin                      |
+-----------------------+---------------------------------+
| A1                    | Analog pin                      |
+-----------------------+---------------------------------+
| D0                    | Digital pin                     |
+-----------------------+---------------------------------+
| D1/CAM_TRIG           | Digital pin                     |
+-----------------------+---------------------------------+
| I2C_INT#              | i2c interrupt pin               |
+-----------------------+---------------------------------+
| G0/BUS0               | General purpose pin             |
+-----------------------+---------------------------------+
| G1/BUS1               | General purpose pin             |
+-----------------------+---------------------------------+
| G2/BUS2               | General purpose pin             |
+-----------------------+---------------------------------+
| G3/BUS3               | General purpose pin             |
+-----------------------+---------------------------------+
| G4/BUS4               | General purpose pin             |
+-----------------------+---------------------------------+
| G5/BUS5               | General purpose pin             |
+-----------------------+---------------------------------+
| G6/BUS6               | General purpose pin             |
+-----------------------+---------------------------------+
| G7/BUS7               | General purpose pin             |
+-----------------------+---------------------------------+
| G8                    | General purpose pin             |
+-----------------------+---------------------------------+
| G9/ADC_D-/CAM_HSYNC   | General purpose pin             |
+-----------------------+---------------------------------+
| G10/ADC_D+/CAM_VSYNC  | General purpose pin             |
+-----------------------+---------------------------------+
| G11/SWO               | General purpose pin             |
+-----------------------+---------------------------------+
| SPI_CS                | General purpose pin             |
+-----------------------+---------------------------------+

A detailed definition of the Micromod standard can be found on the
`Micromod specification website`_

Requirements
************

This shield can only be used with a board which provides a configuration for
Micromod connectors and defines node aliases for UART, I2C and SPI interfaces (see
:ref:`shields` for more details).

Programming
***********

Set ``--shield innblue_cb_rs485_m1`` when you invoke ``west build``. For
example:

.. zephyr-app-commands::
   :zephyr-app: samples/net/cellular_modem/
   :board: pb_nrf5340/nrf5340/cpuapp
   :shield: innblue_cb_rs485_m1
   :goals: build

References
**********

.. target-notes::

.. _Micromod specification website:
   https://www.sparkfun.com/micromod
