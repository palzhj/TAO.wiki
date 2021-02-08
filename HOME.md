This is a DAQ project for SiPM readout testing in JUNO TAO.

# Hardware

The hardware includes:
* Xilinx Evaluation Kit [KC705](https://www.xilinx.com/products/boards-and-kits/ek-k7-kc705-g.html) for control and readout through the FMC HPC/LPC. The hardware based network processors ([SiTCP](https://github.com/BeeBeansTechnologies/sitcpy)) are employed for data transmission via GbE. 

<img src="https://github.com/palzhj/TAO/blob/master/photo/XC7K325T-2FFG900C.jpg" width="400" class="center"/>

* The HDMI_FMC is a FMC expansion board designed by IHEP to connect multiple test board with HDMI cables

<img src="https://github.com/palzhj/TAO/blob/master/photo/HDMI_FMC_MARK.jpg" width="400" class="center"/>

* The TAO_WIRE_BONDING_TEST is a test board designed by IHEP to provide an SiPM evaluation kit for the KLauS bare die via wire-bonding. 

<img src="https://github.com/palzhj/TAO/blob/master/photo/TAO_WIRE_BONDING_TEST_mark.jpg" width="500" class="center"/>

## Hardware acceptance test

### KC705
Close J4 with wire jumper

### HDMI_FMC 

Acceptance test procedure:
1. PCB production and main components SMT
* After receive the PCB assembled with the main components, We perform the visual inspection for the soldering point.
* Use multimeter to check the power network internal resistance, in case there's a short circuit.

<table border="solid" cellspacing="0" cellpadding="10" frame="solid" rules="solid">
<tr align="center" valign="center"> 
<th>Board ID</th> <th>VADJ(C11)</th> <th>3V3(C10)</th> <th>12V0(C19)</th>
</tr>
<tr> <td>01</td> <td>OK</td> <td>OK</td> <td>OK</td> </tr>
<tr> <td>02</td> <td>OK</td> <td>OK</td> <td>OK</td> </tr>
</table>

* Connect to KC705 FMC LPC, power on, use multimeter to check the voltage of each power network.

<table border="solid" cellspacing="0" cellpadding="10" frame="solid" rules="solid">
<tr align="center" valign="center"> 
<th>Board ID</th> <th>VADJ(C11)</th> <th>3V3(C10)</th> <th>12V0(C19)</th> <th>5V0_A(C43)</th> <th>5V0_B(C39)</th>
</tr>
<tr> <td>2011210001</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> </tr>
<tr> <td>2011210002</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> </tr>
</table>

* Use TI [USB-TO-GPIO](https://www.ti.com/tool/USB-TO-GPIO) connect J1, power on KC705, run TI [FUSION_DIGITAL_POWER_DESIGNER](https://www.ti.com/tool/FUSION_DIGITAL_POWER_DESIGNER) to download the [config file](https://github.com/palzhj/TAO/blob/master/power/HDMI_FMC.tifsp). The LED near HDMI connector shows the status of the output power line.

### TAO_WIRE_BONDING_TEST

Acceptance test procedure:
1. PCB production and main components SMT
* After receive the PCB assembled with the main components, We perform the visual inspection for the soldering point.
* Use multimeter to check the power network internal resistance, in case there's a short circuit.

<table border="solid" cellspacing="0" cellpadding="10" frame="solid" rules="solid">
<tr align="center" valign="center"> 
<th>Board ID</th> <th>1V8A(C14)</th> <th>3V3A(C16)</th> <th>1V8D(C18)</th> <th>3V3D(C20)</th>
</tr>
<tr> <td>2011210001</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> </tr>
<tr> <td>2011210002</td> <td> >1M Ohm </td> <td> >0.6M Ohm </td> <td> >3.25K Ohm </td> <td> >5.17K Ohm </td> </tr>
<tr> <td>2012150001</td> <td>-</td> <td>-</td> <td>-</td> <td>-</td> </tr>
<tr> <td>2012150002</td> <td>-</td> <td>-</td> <td>-</td> <td>-</td> </tr>
<tr> <td>2012150003</td> <td>-</td> <td>-</td> <td>-</td> <td>-</td> </tr>
<tr> <td>2012150004</td> <td>-</td> <td>-</td> <td>-</td> <td>-</td> </tr>
<tr> <td>2012150005</td> <td>-</td> <td>-</td> <td>-</td> <td>-</td> </tr>
<tr> <td>2012150006</td> <td>-</td> <td>-</td> <td>-</td> <td>-</td> </tr>
<tr> <td>2012150007</td> <td>-</td> <td>-</td> <td>-</td> <td>-</td> </tr>
<tr> <td>2012150008</td> <td>-</td> <td>-</td> <td>-</td> <td>-</td> </tr>
</table>

* Connect to HDMI_FMC via HDMI cable(J11), Power on, use multimeter to check the voltage of each power network.

<table border="solid" cellspacing="0" cellpadding="10" frame="solid" rules="solid" >
<tr align="center" valign="center">
<th>Board ID</th> <th>1V8A(C14)</th> <th>3V3A(C16)</th> <th>1V8D(C18)</th> <th>3V3D(C20)</th> <th>REF1V2(C60)</th> <th>REF1V8(C85)</th> <th>Remove R3</th>
</tr>
<tr> <td>2011210001</td> <td>1.80V</td> <td>3.31V</td> <td>1.81V</td> <td>3.31V</td> <td>1.20V</td> <td>1.80V</td> <td>Yes</td> </tr>
<tr> <td>2011210002</td> <td>1.79V</td> <td>3.31V</td> <td>1.81V</td> <td>3.31V</td> <td>1.20V</td> <td>1.80V</td> <td>Yes</td> </tr>
<tr> <td>2012150001</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>Yes</td> </tr>
<tr> <td>2012150002</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>Yes</td> </tr>
<tr> <td>2012150003</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>Yes</td> </tr>
<tr> <td>2012150004</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>Yes</td> </tr>
<tr> <td>2012150005</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>Yes</td> </tr>
<tr> <td>2012150006</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>Yes</td> </tr>
<tr> <td>2012150007</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>OK</td> <td>Yes</td> </tr>
<tr> <td>2012150008</td> <td>1.79V</td> <td>3.30V</td> <td>1.79V</td> <td>3.29V</td> <td>1.19V</td> <td>1.79V</td> <td>Yes</td> </tr>
</table>

2. Wire-bonding of KLauS bare die 
* Conductive adhesive between die and PCB, Heat curing at 120 degree for 1 hour
* 25um golden wire ball soldering
* Low temperature glue for wire protection

3. Final Exam
Power on, Use multimeter to re-check the voltage of each power network.

<table border="solid" cellspacing="0" cellpadding="10" frame="solid" rules="solid">
<tr align="center" valign="center"> 
<th>Board ID</th> <th>KLauS</th> 
</tr>
<tr> <td>2011210001</td> <td>OK</td> </tr>
<tr> <td>2011210002</td> <td>OK</td> </tr>
<tr> <td>2012150001</td> <td>OK</td> </tr>
<tr> <td>2012150002</td> <td>OK</td> </tr>
<tr> <td>2012150003</td> <td>OK</td> </tr>
<tr> <td>2012150004</td> <td>-</td> </tr>
<tr> <td>2012150005</td> <td>-</td> </tr>
<tr> <td>2012150006</td> <td>-</td> </tr>
<tr> <td>2012150007</td> <td>-</td> </tr>
<tr> <td>2012150008</td> <td>-</td> </tr>
</table>

# Firmware/Verilog

<img src="https://github.com/palzhj/TAO/blob/master/photo/firmware.png" width="400" class="center"/>

## Register description

<table border="solid" cellspacing="0" cellpadding="10" frame="solid" rules="solid">
<tr align="center" valign="center"> 
<th>Address</th> <th>R/W</th> <th>Description</th> <th>Default value</th>
</tr>
<tr> <td>0x00-03 </td> <td>R</td> <td>Synthesis date: YY MM DD NN (binary-coded decimal expression) Y=Last two figures of A.D., M=Month, D=Date, N=Number of synthesis on the same date. </td> <td>-</td> </tr>
<tr> <td>0x04</td> <td>R</td> <td>Firmware Version </td> <td>-</td> </tr>
<tr> <td>0x05</td> <td>R</td> <td>DIPSW Status: On:0; OFF:1 </td> <td>-</td> </tr>
<tr> <td>0x06</td> <td>W/R</td> <td>LED control</td> <td>0x0</td> </tr>
<tr> <td>0x07~0x17</td> <td>W/R</td> <td>NULL</td> <td>0x0</td> </tr>
<tr> <td>0x18~0x1F</td> <td>W/R</td> <td>Power Enable</td> <td>0x0</td> </tr>
<tr> <td>0x20~0x27</td> <td>R</td> <td>LVDS linked</td> <td>-</td> </tr>
<tr> <td>0x28~0x2F</td> <td>R</td> <td>LVDS FIFO Full</td> <td>-</td> </tr>
<tr> <td>0x30~0x33</td> <td>R</td> <td>Number of bytes in TCP FIFO</td> <td>-</td> </tr>
<tr> <td>0x34~0x47</td> <td>W/R</td> <td>NULL</td> <td>0x0</td> </tr>
<tr> <td>0x48~0x4F</td> <td>W/R</td> <td>Chip interface Reset</td> <td>0x0</td> </tr>
<tr> <td>0x50</td> <td>W/R</td> <td>Channel select</td> <td>0x0</td> </tr>
<tr> <td>0x60~0x61</td> <td>R</td> <td>LVDS channel error counter</td> <td></td> </tr>
<tr> <td>0x62~0x7F</td> <td>W/R</td> <td>NULL</td> <td>0x0</td> </tr>
<tr> <td>0x100~0x1FF</td> <td>W/R</td> <td>FPGA XADC</td> <td></td> </tr>
<tr> <td>0x200~0x2FF</td> <td>W/R</td> <td>I2C LPC_PORTA</td> <td></td> </tr>
<tr> <td>0x300~0x3FF</td> <td>W/R</td> <td>I2C LPC_PORTB</td> <td></td> </tr>
<tr> <td>0x400~0x4FF</td> <td>W/R</td> <td>I2C LPC_PMBUS</td> <td></td> </tr>
<tr> <td>0x500~0x5FF</td> <td>W/R</td> <td>I2C HPC_PORTA</td> <td></td> </tr>
<tr> <td>0x600~0x6FF</td> <td>W/R</td> <td>I2C HPC_PORTA</td> <td></td> </tr>
<tr> <td>0x700~0x7FF</td> <td>W/R</td> <td>I2C HPC_PMBUS</td> <td></td> </tr>
<tr> <td></td> <td></td> <td></td> <td></td> </tr>
</table>

# Software/Scripts

Run python3 gui_config.py

## LVDS Data Format 

<table border="solid" cellspacing="0" cellpadding="10" frame="solid" rules="solid">
<tr align="center" valign="center"> 
<td>47</td>
<td>46</td>
<td>45</td>
<td>44</td>
<td>43</td>
<td>42</td>
<td>41</td>
<td>40</td>
<td>39</td>
<td>38</td>
<td>37</td>
<td>36</td>
<td>35</td>
<td>34</td>
<td>33</td>
<td>32</td>
<td>31</td>
<td>30</td>
<td>29</td>
<td>28</td>
<td>27</td>
<td>26</td>
<td>25</td>
<td>24</td>
<td>23</td>
<td>22</td>
<td>21</td>
<td>20</td>
<td>19</td>
<td>18</td>
<td>17</td>
<td>16</td>
<td>15</td>
<td>14</td>
<td>13</td>
<td>12</td>
<td>11</td>
<td>10</td>
<td>9</td>
<td>8</td>
<td>7</td>
<td>6</td>
<td>5</td>
<td>4</td>
<td>3</td>
<td>2</td>
<td>1</td>
<td>0</td>
</tr>
<tr align="center" valign="center"> 
<td colspan="8">0x3F</td>
<td colspan="8">Chip ID</td>
<td colspan="16">Frame ID</td>
<td colspan="16">Event Number</td>
</tr>
<tr align="center" valign="center"> 
<td colspan="48">Event</td>
</tr>
<tr align="center" valign="center"> 
<td colspan="48">......</td>
</tr>
<tr align="center" valign="center"> 
<td colspan="48">Event</td>
</tr>
<tr align="center" valign="center"> 
<td colspan="8">0x3F</td>
<td colspan="16">CRC</td>
<td>frame full</td>
<td>data full</td>
<td colspan="6">0x3F</td>
<td colspan="16">0xFFFF</td>
</tr>
</table>