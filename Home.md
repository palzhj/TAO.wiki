This is a DAQ project for SiPM readout testing in JUNO TAO.

# Hardware

The hardware includes:
* Xilinx Evaluation Kit KC705 for control and readout through the FMC HPC/LPC. The hardware based network processors ([SiTCP](https://github.com/BeeBeansTechnologies/sitcpy)) are employed for data transmission via GbE. 
* The HDMI_FMC is a FMC expansion board designed by IHEP to connect multiple test board with HDMI cables
* The TAO_WIRE_BONDING_TEST is a test board designed by IHEP to provide an SiPM evaluation kit for the KLauS chip via wire-bonding. 
