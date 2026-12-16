# Troubleshooting

## The board does nothing on battery

Boards ship in storage mode, with the battery rail switched off. Your firmware must set **GPIO 21 high** to switch it on. The board runs from USB-C or `VIN` without it.

## The battery rail switched itself off

The hardware lockout switches the battery rail off when:

- the battery drops to about 2.6 V (undervoltage)
- the battery rises above about 4.6 V (overvoltage)
- the 100k NTC reads too hot (over-temperature)

Fix the cause (charge the battery from USB-C or solar, or let it cool), then switch the rail on again with GPIO 21.

## The battery won't charge

- Check the battery connection status on GPIO 16 and the charger status over I²C (BQ25188 at `0x6A`).
- On the MODULE, check that 10k and 100k NTCs are fitted. Without them the charger and lockout can't read the temperature.
- Check the battery is a single cell (1S) and that the charge voltage set over I²C suits its chemistry.

## The board resets or drops out under heavy load

- From the battery, the JST connector is rated 2 A. Above about 1.5 A, keep the cell above 3.0 V so the regulator stays in buck mode.
- Use a battery that can supply the current your project needs.

## The computer doesn't see the board

- Use a data-capable USB-C cable.
- Hold **BOOT**, tap **RESET**, release **BOOT**, then upload again.
- In the Arduino IDE, set **USB CDC On Boot: Enabled**.

## An I²C device doesn't answer

- Internal bus: GPIO 17 (SCL) and GPIO 18 (SDA). External bus: GPIO 1 (SDA) and GPIO 2 (SCL).
- Run the bus at 400 kHz; the charger and fuel gauge are rated for 400 kHz.
- The LOGGER's magnetometer (`0x30`) only answers when the IMU is in pass-through mode.
