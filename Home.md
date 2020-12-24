This is a DAQ project for SiPM readout testing in JUNO TAO.

# Hardware

The hardware includes:
* Xilinx Evaluation Kit KC705 for control and readout through the FMC HPC/LPC. The hardware based network processors ([SiTCP](https://github.com/BeeBeansTechnologies/sitcpy)) are employed for data transmission via GbE. 
* The HDMI_FMC is a FMC expansion board designed by IHEP to connect multiple test board with HDMI cables
* The TAO_WIRE_BONDING_TEST is a test board designed by IHEP to provide an SiPM evaluation kit for the KLauS bare die via wire-bonding. 

## Hardware acceptance test

### KC705
JUMPER

### HDMI_FMC 
PMBUS

### TAO_WIRE_BONDING_TEST

Acceptance test procedure:
1. PCB production and main components SMT
* After receive the PCB assembled with the main components, We perform the visual inspection for the soldering point.
* Use multimeter to check the power network internal resistance, in case there's a short circuit.

| Board ID | 1V8A(C14) | 3V3A(C16) | 1V8D(C18) | 3V3D(C20) |
|          |           |           |           |           |

<table border="solid"  width="500px" height="150px" cellspacing="0" cellpadding="10" frame="solid" rules="solid" >
<thead>
<caption>课程表</caption>
<tr align="center" valign="center" bgcolor="pink">
<th>星期一</th>
<th>星期二</th>
<th>星期四</th>
<th>星期五</th>
</tr>
</thead>
<tbody align="center" valign="center">
<tr >
<td rowspan="2">语文</td>
<td>数学</td>
<td>英语</td>
<td>生物</td>
			 	</tr>
<tr>

<td>数学</td>
<td>英语</td>
<td>生物</td>
</tr>
<tr>
<td colspan="4">课间活动</td>
			
</tr>
</tbody>
<tfoot align="center" valign="center">
<tr>
<td>语文</td>
<td>数学</td>
<td >英语</td>
<td>生物</td>
</tr>
<tr>
<td>语文</td>
<td>数学</td>
<td>英语</td>
<td>生物</td>
</tr>
</tfoot>
</table>


* Power on, Use multimeter to check the voltage of each power network.

| Board ID | 1V8A(C14) | 3V3A(C16) | 1V8D(C18) | 3V3D(C20) | REF1V2(C60) | REF1V8(C58) |
|          |           |           |           |           |             |             |

2. Wire-bonding of KLauS bare die 
* Conductive Adhesive between die and PCB, Heat curing at 120 degree for 1 hour
* 25um golden wire ball soldering
* Low temperature glue for protection

3. Final Exam
Power on, Use multimeter to re-check the voltage of each power network.

# Firmware/Verilog

# Software/Scripts
