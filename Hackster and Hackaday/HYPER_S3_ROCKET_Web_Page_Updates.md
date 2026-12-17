# Hackaday.io and Hackster.io updates

Targeted swaps only. Everything else on both pages stays as is.

## Hackaday.io

**Protect bullet:**
> **Protect:** a Triple Safety Vault™: double hardware safety plus active monitoring. The charger IC and a load switch lockout guard the battery on charge and discharge, and firmware can lock it out too.

**Spec swaps:**
- 5.62 µA lockout draw → about 80 µA in deep sleep
- One-pin voltage/current reading → MAX17260 fuel gauge (I²C), connection status on GPIO 16
- eFuse → load switch, supervisor and comparators
- Add: ships in storage mode, battery enabled by GPIO 21

**Components:** remove TPS259461 eFuse. Add MAX17260, TLV803E, TLV4031, TLV4021.

## Hackster.io

**Safety vault line:**
> A Triple Safety Vault™: double hardware safety plus active monitoring. The charger IC and a load switch lockout guard the battery on charge and discharge, even if your code crashes, and firmware can lock it out too.

**GPIO 16 edit note:**
> **Edit:** added a MAX17260 fuel gauge. GPIO 16 now reports battery connection status; GPIO 21 switches the battery on and off.

**Things used:** remove eFuse TPS259461. Add MAX17260, TLV803E, TLV4031/TLV4021.

## New log (both sites)

**PROTECT - The Triple Safety Vault™**

The eFuse is replaced by a load switch, supervisor and comparators, cutting deep-sleep current to about 80 µA.

- **Hardware safety 1, charger (BQ25188):** current limits, short protection, temperature control
- **Hardware safety 2, load switch:** disconnects the battery on under/overvoltage or over-temperature, charging or discharging
- **Active monitoring:** MAX17260 fuel gauge, connection status on GPIO 16, firmware lockout on GPIO 21

[Add: Hyper_S3_Rocket_Triple_Safety_Vault.png]

**Log image / thumbnail:** Hyper_S3_Rocket_Triple_Safety_Vault_Emblem.png

## Images to replace (both sites)

- Block diagram: Hyper-S3-Rocket-Function-Block-Diagram-Dark.png (Hackaday), Hyper-S3-Rocket-Function-Block-Diagram.png (Hackster)
- GPIO allocation: Hyper_S3_Rocket_Pinout_GPIO-Allocation.png
