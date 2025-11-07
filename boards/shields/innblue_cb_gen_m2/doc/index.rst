.. _innblue_cb_sm_rs485:

innblue CB Gen M2 Shield
###############################################

innblue CarrierBoard Generic M2 Shield
###############################################

Overview
********

The innblue CB Gen M2 is a MicroMod Carrier Shield, inspired by Sparkfun
Micromod standard.

The shield is designed to be used on dual M2 carrier boards, 
this is the definition for the SECOND M2 connector.

It has "gen" = generic marker, meaning it can be used with any.

.. figure:: img/innblue_cb_gen_m2.png
   :align: center
   :alt: innblue CarrierBoard Gen M2 Shield

   innblue CarrierBoard Gen M2 Shield



Pins Assignment of innblue CarrierBoard Gen M2 Shield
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
| micromod_1_i2c alias  | i2c 1                           |
+-----------------------+---------------------------------+
| micromod_2_i2c alias  | i2c 2                           |
+-----------------------+---------------------------------+
| micromod_1_spi alias  | SPI 1                           |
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

Set ``--shield innblue_cb_gen_m2`` when you invoke ``west build``. For
example:

.. zephyr-app-commands::
   :zephyr-app: samples/net/cellular_modem/
   :board: pb_nrf9151/nrf9151/ns
   :shield: innblue_cb_gen_m2
   :goals: build

References
**********

.. target-notes::

.. _Micromod specification website:
   https://www.sparkfun.com/micromod
