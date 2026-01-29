ONE WARE offers a VHDL UART project that allows quick and easy evaluation of the ONE AI generated VHDL model.

You need a FPGA board with USB UART connected to FPGA fabric pins. In case you have FPGA SoC board you may need additional USB UART adapter and flyby cables. The VHDL demo comes with a System Verilog top file, but do not worry System Verilog knowledge is not needed at all.

# Getting started
To get started you do not need even use ONE WARE Studio, you can use readily available files. First you need the VHDL UART demo files available from ONE WARE website click [here](https://one-ware.com/de/docs/one-ai/tutorials/vhdl-demo/), then you need the CNN VHDL exported files available from github click [here](https://github.com/one-ware/OneAI_demo_datasets/tree/main/models/nist_sd19_sorted/vhdl). You do not need to-do any AI related training or generate any files or write any code. Just use what is already freely available online.

# Porting 
Porting to new board is rather simple. First you need to setup clock frequency and baudrate, for this you need edit file UART_Image_Interface.vhd

entity UART_Image_Interface is\
    generic (\
        CLK_FREQ    : natural := 100_000_000;  -- System clock frequency in Hz\
        BAUD_RATE   : natural := 3_000_000;    --115200;      -- UART baud rate

The defaults are for 100MHz clock and 3Mbaud baudrate. The best is to leave them as is and add a 100MHz PLL in your System Verilog toplevel file cnn_fpga_demo.v:

    // Use 100MHz clock as main system clock
    // assign system_clk = hvio_pllrefclk;
    
    // insert PLL here
    PLL100MHz PLL(
        .clki_i(hvio_pllrefclk ),
        .rstn_i(1'b1 ),
        .clkop_o(system_clk ),

This is an example how to add PLL to Lattice FPGA design, was initially tested on CR00103-03 FPGA board. The PLL you need to create with Radiant IP catalog.

    // Use 100MHz clock as main system clock
    // assign system_clk = hvio_pllrefclk;

    // insert PLL here	 
    PLL100MHz PLL(
        .inclk0(hvio_pllrefclk ),
        .areset(1'b0 ),
        .c0(system_clk ),
        .locked( ));	 

This example for Altera devices.

# Testing
For testing ONE WARE provides a nice python application that uses your webcam and sends the image data to the FPGA CNN. And result is displayed in numeric form. You need to provide COM port name and baudrate when starting this script.

