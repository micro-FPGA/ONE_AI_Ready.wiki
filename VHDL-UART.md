ONE WARE offers a VHDL UART project that allows quick and easy evaluation of the ONE AI generated VHDL model.

You need a FPGA board with USB UART connected to FPGA fabric pins. In case you have FPGA SoC board you may need additional USB UART adapter and flyby cables. The VHDL demo comes with a System Verilog top file, but do not worry System Verilog knowledge is not needed at all.

Porting to new board is rather simple. First you need to setup clock frequency and baudrate, for this you need edit file UART_Image_Interface.vhd

entity UART_Image_Interface is\
    generic (\
        CLK_FREQ    : natural := 100_000_000;  -- System clock frequency in Hz\
        BAUD_RATE   : natural := 3_000_000;    --115200;      -- UART baud rate

The defaults are for 100MHz clock and 3Mbaud baudrate. The best is to leave them as is and add a 100MHz PLL in your System Verilog toplevel file.


