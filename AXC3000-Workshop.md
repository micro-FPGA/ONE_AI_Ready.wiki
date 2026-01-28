In 2025 Arrow organized a series of workshops with ONE AI targeting AXC3000 board designed by Trenz Electronics. At workshops a custom CRUVI adapter [TEC0278](https://www.arrow.de/products/tec0278-01/trenz-electronic-gmbh) was used to add a camera flex connector to AXC3000, this adapter is available from Arrow [here](https://www.arrow.de/products/tec0278-01/trenz-electronic-gmbh). CRUVI [CR00300](https://www.trenz-electronic.de/en/CRUVI-HS-15-pin-CSI-2-Camera-Adapter/CR00300-01) adapter can be used as well, it is available from the Trenz Electronics online shop. You also need a mira220 based camera board with Raspberry Pi connector and flex cable. Unfortunatly all the mira220 camera boards ship without lens, so the lens need to buy separatly. 

The workshop code is available from GitHub [here](https://github.com/ArrowElectronics/altera_workshops). 

# Porting

The same Quartus project can also be used with AXE5000, the pinout is the same. Unfortunatly changing the FPGA device does not work well, there is problem migrating one IP core.

# Testing

There are precompiled SOF files available. But those do not work, we tried and got CNN output stuck 0, no values reported.