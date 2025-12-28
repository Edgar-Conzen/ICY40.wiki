<p align="center">
  <img src="https://github.com/Edgar-Conzen/ICY40/blob/main/Doc/ICY40_LOGO_small.jpg" alt="Logo" width="150">
</p>   

<h1 align="center">
  ICY40 Components
</h1>

## The Case

Electronic components like those used on the ICY40 board are extremely susceptible to electrostatic discharge (ESD). It's a bad idea to have it laying around unprotected on the desktop. Instead I chose to 3D-print an enclosure and provide the three interfaces (USB, PMOD and LCD) with reasonable ESD-protection.

<p align="center">
  <img title="" src="https://github.com/Edgar-Conzen/ICY40/blob/main/Doc/ICY40_Case_Closed_front.jpg" alt="ICY40_Case_Closed_front" width="470">
</p>

The case consists of two half shells. The bottom half contains the base board but underneath the PCB there is a 90x40x3mm stainless steel plate, covered with a thin white PVC sheet for isolation. 

I had to add this oddity to balance out the unexpectedly heavy upper shell.

<p align="center">
  <img title="" src="https://github.com/Edgar-Conzen/ICY40/blob/main/Doc/ICY40_Case_Bottom.jpg" alt="ICY40_Case_Bottom" width="470">
</p>

The upper half shell provides threaded inserts to mount the LCD module and its bezel.

<p align="center">
  <img title="" src="https://github.com/Edgar-Conzen/ICY40/blob/main/Doc/ICY40_Case_Top.jpg" alt="ICY40_Case_Top" width="470">
</p>

## The base board

Due to skillfull component placement and FPGA pinout, the design could be routed on a two layer PCB with the bottom side  flooded with a continuous GND copper plane. This, in combination with a PCB thickness of only 1mm and adequate decoupling capacitors is a proven method to achieve good signal quality.

<p align="center">
  <img title="ICY40_PCB_Top_and_Bottom" src="https://github.com/Edgar-Conzen/ICY40/blob/main/Doc/ICY40_PCB_Top_and_Bottom.jpg" alt="ICY40_PCB_Top_and_Bottom">
</p>

It takes about eight hours, a stereoscopic microscope and a lot of cursing to assemble and hand-solder 181 devices with 730 pads and pitches down to 0.4mm, but the result is always pandering.

<p align="center">
  <img title="ICY40_Full_PCB" src="https://github.com/Edgar-Conzen/ICY40/blob/main/Doc/ICY40_Full_PCB.jpg" alt="ICY40_Full_PCB">
</p>

## The upper floor

Since the OLED module is rather limited, I added a second display for additional programming fun. Pixel- and colour wise it even surpasses the famous C64. A thin (1mm) plexiglass window in the bezel serves as mechanical protection. The LCD connections are routed to a 10pin header via a small adapter board that is attached to the LCDs backside. A short ribbon cable connects the two PCBs.

<p align="center">
  <img title="ICY40_LC-Display_and_Frame" src="https://github.com/Edgar-Conzen/ICY40/blob/main/Doc/ICY40_LC-Display_and_Frame.jpg" width="464" alt="ICY40_LC-Display_and_Frame">
</p>
<p align="center">
  <img title="ICY40_LCD_backside" src="https://github.com/Edgar-Conzen/ICY40/blob/main/Doc/ICY40_LCD_backside.jpg" width="460" alt="ICY40_LCD_backside"><img title="ICY40_Case_Closed_back" src="https://github.com/Edgar-Conzen/ICY40/blob/main/Doc/ICY40_Case_Closed_back.jpg" width="460" alt="ICY40_Case_Closed_back">
</p>

The bottom half is covered with a thicker (2mm) plexiglass window, so the push buttons and the 8-fold DIP-Switch had to be height extended. When everything is assembled, the ICY40 weighs about 280 gram.

<p align="center">
  <img title="" src="https://github.com/Edgar-Conzen/ICY40/blob/main/Doc/ICY40_Case_Open_front.jpg" alt="ICY40_Case_Open_front.jpg" width="600" alt="ICY40_Case_Open_front">
</p>