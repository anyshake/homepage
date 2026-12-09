---
sidebar_position: 2
title: ADC Calibration
slug: adc-calibration
---

Current E-C111G/E-C121G firmware includes an ADS1262 offset calibration mode. It measures the zero-input offset on each geophone channel and saves the three corrections in EEPROM. No separate calibration firmware or programmer is needed. Early boards adjusted with an onboard trimpot do not require this procedure.

:::info
ADC calibration used to require flashing the standalone [trimbit](https://github.com/anyshake/trimbit) firmware. Its calibration function is now part of the main E-C111G/E-C121G firmware, so trimbit is deprecated and kept for reference only. Do not flash trimbit on current boards; use the procedure below instead.
:::

![Early board with trimpot](img/adc-calibration/on-board-trimpot.webp)

1. Power off, note your acquisition switch settings, and disconnect the geophones. Short the positive and negative input of **each channel** together with a shorting plug so the differential input is zero.

    ![Shorting plugs](img/adc-calibration/shorting-terminals.webp)

2. Set `BOOT0=0`, `BOOT1=1` and OPTIONS bits **1, 2, 3** to **0, 1, 0** respectively. Power on. If calibration data already exists, the OLED warns you before continuing.
3. Follow the OLED prompts: keep BOOT1 high (right) with the inputs shorted, then set all three OPTIONS bits to 1. After each channel finishes, switch off **only the bit requested**: bit 1 for EHZ, bit 2 for EHE, then bit 3 for EHN.
4. At step 6, set BOOT1 low (left) to write the new offsets. Wait for **All Complete!** before removing power.
5. With power off, remove the shorts, reconnect the geophones, restore your acquisition OPTIONS and leave `BOOT0=0`, `BOOT1=0`. Power on to resume recording with the stored corrections.
