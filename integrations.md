# Firmware integration notes (picofusion R3)

## U2 ICM-45686 (SPI1)

- Disable the AP_SDO (pin 1) internal pull-up while SPI is active:
  `pads_ap_sdo_pe_trim_d2a[0] = 0` (DS-000577 pin table).
- Disable the pin 9 internal pull-up; pin 9 is driven as FSYNC from GPIO14 (PWM7A)
  (optional R14 pull-down, DNP): `pads_int2_pe_trim_d2a[0] = 0` (DS-000577 pin table).

## U4 BMP581 (I2C0, 0x47)

- INT is tied to GND: keep `INT_CONFIG.int_en = 0`, the reset default
  (BST-BMP581-DS004 section 6.2).

## U1 RP2354A: USB VBUS detect (GPIO25)

- GPIO25 senses VBUS through a 10K/15K divider (3.0 V at 5 V VBUS). Disable the
  GPIO25 internal pull-down for extra margin; the divider works without it.
- Read it as a plain input, or use GPIO25's USB VBUS DET function so the USB
  controller sees real VBUS instead of TinyUSB's default forced detect.

## U1 RP2354A: UART RX inputs

- Enable the internal pull-ups on GPIO1 (UART0 RX, GNSS) and GPIO5 (UART1 RX,
  telemetry); they float if the carrier leaves those castellations unconnected.

## U1 RP2354A: on-chip core regulator

- DVDD comes from U8 (TLV75511, 1.1 V); the on-chip regulator is unused (VREG_FB
  to GND, no inductor). It still powers up and draws about 400 µA until disabled:
  write 1 to the VREG register's `HIZ` field early in boot (RP2350 datasheet,
  section 6.3). Never put it in low-power mode.
