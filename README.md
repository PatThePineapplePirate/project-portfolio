<!-- # Project Portfolio -->
A selection of hands-on hardware projects I've designed and built alongside a 10-year career in data analytics. These projects cover embedded systems and sensor integration, FPV quadcopters, RF and LoRa mesh networking, 3D-printed prototypes, and self-hosted infrastructure. 

<!--
<p align="center"><img alt="Dell Inspiron 6000 laptop model nameplate" src="images/dell-laptop-model.jpg" width="48%" loading="lazy"><img alt="finished digital frame powered on to desktop" src="images/digital-frame-front.jpg" width="48%" loading="lazy"></p>
-->

## Table of Contents

  - [Desktop Weather Station](#weather)
  - [3D Printer Station](#3d-printer)
  - [FPV Quadcopter](#quad)
  - [Homelab Mini Rack](#mini-rack)
  - [LoRa Mesh Nodes](#lora)
  - [Radio and SDR](#sdr)
  - [Digital Picture Frame](#picture-frame)

## <a name="weather"></a>Desktop Weather Station

### A Raspberry Pi Pico data acquisition project. 
This project was an exploration into data acquisition. It also served as a way for me to learn about agentic coding by integrating Claude Code into VS code. I incorporated some temperature/humidity/pressure sensors, buttons, and SD card interface to record and infer some data for later visualization in HomeAssistant or other software. The buttons and screen allowed for things like setting the date and time, and rotating the metrics being displayed for verification. 

<p align="center"><img alt="schematic image" src="images/weather-station/schematic.png" width="600" loading="lazy"></p>
<p align="center"> A generated schematic for the weather station.</p>
<p align="center"><img alt="complete weather station build" src="images/weather-station/proto-off.png" width="600" loading="lazy"></p>
<p align="center"> The finished prototype of the weather station.</p>
<p align="center"><img alt="running and logging" src="images/weather-station/proto-on.png" width="600" loading="lazy"></p>
<p align="center"> The weather station online and logging data to the SD card.</p>

<br>
<br>

<!-- side by side images -->
<!-- <p align="center"><img alt="tower sketch overall" src="images/Blueprint-Layout.jpg" width="48%" loading="lazy"><img alt="tower sketch by platform" src="images/Blueprint-Levels.jpg" width="48%" loading="lazy"></p>
<!-- <p align="center"> Design sketches for the 3D printer tower.</p> --> 


## <a name="3d-printer"></a>3D Printer Hub

### An all-inclusive 3D printing station.
I designed this 3D printing tower to be a one-stop shop for all of my 3D printing needs as it has all of the maintenance and finishing tools stored within the tower. Features include modular gridfinity storage for tools, a custom designed air filter mount that allows for negative pressure and filtered exhaust while printing, integrated lighting and smoke detector, and a vibration dampening base. 

<p align="center"><a href="https://www.youtube.com/watch?v=ngvsAaQiqiA"><img src="images/3d-printer/timelapseThumbnail.jpg" width="600" loading="lazy" alt="PrusaMk4 kit assembly timelapse"></a></p>
<p align="center"> PrusaMk4 kit assembly timelapse.</p>
<p align="center"><img alt="tower sketch overall" src="images/3d-printer/Blueprint-Layout.jpg" width="48%" loading="lazy"><img alt="completed tower" src="images/3d-printer/Full-Stack-Lights-On.jpg" width="48%" loading="lazy"></p>
<p align="center"> Design sketches and the finished 3D printer tower.</p>
<p align="center"><img alt="tower lower section" src="images/3d-printer/Bottom-Layer-Printer.jpg" width="48%" loading="lazy"><img alt="tower upper section" src="images/3d-printer/Middle-Layer-Filament-and-Tools.jpg" width="48%" loading="lazy"></p>
<p align="center"> Lower and upper levels of the 3D printer tower.</p>

<br>
<br>

## <a name="quad"></a>FPV Quadcopter

### Building, tuning, flying, and repairing 5" FPV quadcopters.
FPV quadcopters were an exciting interest to pursue as they allowed me to scratch a lot of different hobby itches at once. I could design, build, and tune the craft, enjoy flying them, edit session videos as archive recaps, and then upgrade and maintain after crashes or hard sessions. I started with an inexpensive build and slowly upgraded my vision system, transmitter, and kit as my experience grew, eventually culminating in a much more refined second quadcopter build. 

<p align="center"><img alt="flight-ready quadcopters" src="images/FPV/First-and-Second-Complete.jpg" width="600" loading="lazy"></p>
<p align="center"> My first (L) and second (R) 5" quadcopter builds, ready for flight.</p>
<p align="center"><img alt="quadcopter repair" src="images/FPV/Frame-Rebuild.jpg" width="600" loading="lazy"></p>
<p align="center"> Reconstruction of the first quadcopter after a crash cracked the frame.</p>
<p align="center"><img alt="fpv accessories" src="images/FPV/FPV-Travel-Case-2.jpg" width="600" loading="lazy"></p>
<p align="center"> FPV kit: batteries, goggles, radio transmitter.</p>

<br>
<br>

## <a name="mini-rack"></a>Homelab Mini Rack

### A test platform for home automation.
Adding on to an old desktop that is used for homelab experiments such as networking and software testing, this 10" mini rack allowed for a fun modular platform for new experiments. I designed a 1U mount for a network switch and Raspberry Pi in Onshape, and after several cut down prototypes had a perfect finished product. The Raspberry Pi runs HomeAssistant in a Docker container in Pi OS. The Pi, some smarthome sensors, and IoT devices are separated onto an IoT VLAN for security, and together this setup provides a customizable dashboard and automation platform for experimentation and growth. 

<p align="center"><img alt="design and measurements" src="images/mini-rack/1U Switch and Pi Holder.png" width="600" loading="lazy"></p>
<p align="center"> The measurements and Onshape CAD design for the 1U 10" rack section. </p>
<p align="center"><img alt="1U section complete" src="images/mini-rack/iteration-and-final.png" width="600" loading="lazy"></p>
<p align="center"> The finished print holding the Raspberry Pi and network switch, sitting on top of iterative prototypes.</p>
<p align="center"><img alt="mini-rack" src="images/mini-rack/minirack.png" width="600" loading="lazy"></p>
<p align="center"> The powered-on 10" mini rack hosting HomeAssistant.</p>

<br>
<br>

## <a name="lora"></a>LoRa Mesh Nodes

### Explorations with Meshtastic and MeshCore on LoRa 915 MHz.
LoRa mesh devices have taught me about a new RF standard, and I have experimented with Meshtastic and MeshCore firmwares on several types of dedicated devices, most ESP32 based. I was able to determine and 3D print the case solutions that worked best for my needs, and am researching and designing an outdoor solar node to provide more maintenance-free access and a wider connection range. 

<p align="center"><img alt="cases" src="images/lora/3dprinted-cases.png" width="600" loading="lazy"></p>
<p align="center"> Some of the 3D printed cases for my devices.</p>
<p align="center"><img alt="all nodes" src="images/lora/lora-nodes.png" width="600" loading="lazy"></p>
<p align="center"> Various LoRa devices and form factors. </p>

<br>
<br>

## <a name="sdr"></a>Radio and SDR

### RF spectrum monitoring using RTL-SDR and SDR++, incl. airband and ADS-B tracking.
An ongoing interest of mine is radio frequency exploration. I set up several radios and RTL-SDRs, interfacing with the SDR++ application, to allow me to learn about different frequencies and protocols. I am actively pursuing my Technician HAM radio license and am looking forward to diving deeper into this rabbit hole. 

<p align="center"><img alt="rtl-sdr hardware" src="images/sdr/dual-rtl-sdr.png" width="600" loading="lazy"></p>
<p align="center"> A dual RTL-SDR enclosure and some antenna hardware.</p>
<p align="center"><img alt="sdr++ monitoring" src="images/sdr/sdrpp.png" width="600" loading="lazy"></p>
<p align="center"> SDR++ running and monitoring the 70cm HAM band. </p>

<br>
<br>

## <a name="picture-frame"></a>Digital Picture Frame

### Giving an old laptop new life.
In trying to reduce my e-waste and give purpose to old technology, I decided to design and build a digital picture frame from and old Dell laptop. The laptop was disassembled and had unnecessary parts like the keyboard and trackpad removed, had wires routed cleanly, then mounted inside a shadowbox frame for display. A wireless mouse and keyboard dongle provided the interface for the computer, and a lightweight linux distro helped with customized displays and power savings. 

<p align="center"><img alt="laptop conversion" src="images/picture-frame/dell-laptop-disassembly.jpg" width="48%" loading="lazy"><img alt="mounting screen on mat" src="images/picture-frame/digital-frame-screen-mat-back.jpg" width="48%" loading="lazy"></p>
<p align="center"> Teardown of the old laptop and mounting the screen to a picture frame.</p>
<p align="center"><img alt="back of frame" src="images/picture-frame/digital-frame-back.jpg" width="48%" loading="lazy"><img alt="completed frame" src="images/picture-frame/digital-frame-front.jpg" width="48%" loading="lazy"></p>
<p align="center"> Final assembly and powering on the new digital picture frame.</p>