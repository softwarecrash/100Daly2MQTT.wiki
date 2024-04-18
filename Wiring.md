# Direct connection to the BMS
## WEMOS D1 Mini
![100Balance BMS Pinout Wemos](https://github.com/softwarecrash/100Balance2MQTT/assets/17761850/9720dcb5-7898-46bc-8d3e-6d02aec742e7)

**If you supply the Wemos externally with power: NEVER use for example 5V output of the battery or similar. ALWAYS use a separate USB power supply (cell phone charger). Otherwise there is a risk that the Wemos will be destroyed!**

**We assume no warranty and / or recourse for destroyed devices.**

### Optional Features
Pin D8 of the Wemos is for the wake. Please connect according to wiring, **NEVER** connect the pin directly to the BMS!

Pin D5 of the Wemos is for the relay. However, this requires a relay with driver module. **NEVER** connect a "naked" relay to the pin!

## ESP-01
![100Balance BMS Pinout ESP01](https://github.com/softwarecrash/100Balance2MQTT/assets/17761850/be9279c5-d072-4bd4-b8f9-87d94d15c167)

**We assume no warranty and / or recourse for destroyed devices.**

# Warnings and notes

:rotating_light: **For a given occasion:** :rotating_light:

No matter whether you have a self-made board or one of our boards. Never (**never never!**) supply them either via the BMS **externally** with power supply via the Wemos, nor with several BMS connect several Wemos via the same power supply!
If you connect batteries in parallel, you will build a GND loop. If you connect batteries in series, you short-circuit the batteries (minus of battery 1 is not equal to minus of battery 2, etc.).

# 