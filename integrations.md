# Firmware integration notes (picofusion R3)

## U4 ICM-45686 (SPI1)

- Disable the AP_SDO (pin 1) internal pull-up while SPI is active:
  `pads_ap_sdo_pe_trim_d2a[0] = 0` (DS-000577 pin table).
- Disable the pin 9 internal pull-up; pin 9 is driven as FSYNC from PWM3A
  (optional R24 pull-down, DNP): `pads_int2_pe_trim_d2a[0] = 0` (DS-000577 pin table).

## U8 BMP581 (I2C0, 0x47)

- INT is tied to GND: keep `INT_CONFIG.int_en = 0`, the reset default
  (BST-BMP581-DS004 section 6.2).

## U2 RP2354B: USB VBUS detect (GPIO4)

- GPIO4 senses VBUS through a 10K/15K divider (3.0 V at 5 V VBUS). Disable the
  GPIO4 internal pull-down for extra margin; the divider works without it.
- Read it as a plain input, or use GPIO4's USB VBUS DET function so the USB
  controller sees real VBUS instead of TinyUSB's default forced detect.

## U2 RP2354B: UART RX inputs

- Enable the internal pull-ups on GPIO13 (UART0 RX, GNSS) and GPIO25 (UART1 RX,
  telemetry); they float if the carrier leaves those castellations unconnected.
