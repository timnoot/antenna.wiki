## antenna software
### SDR++/SDR-PP
#### link: https://www.sdrpp.org/

#### installation:
download the latest version of *SDR++* and install. 

then download the [RTL-SDR drivers](rtl-sdr drivers :https://github.com/rtlsdrblog/rtl-sdr-blog/releases )  and put the *rtlstr.dll* in the sdr++/pp install folder. 

Now you can connect the **rtl-sdr dongle** to your computer, but it wont recognize it just jet. It still needs an other driver. download  [zadig](https://zadig.akeo.ie/) start the program and check the top four options under the options menu. select bulk-In interface (interface 0) and make sure the **usb id  is 0BDA 2838 00** then click Install Driver. 

#### use:
1. open SDR++ and select RTL-SDR 
2. Select NFM under the radio tab and set the filter to 50 kHz write 50000 in the bandwidth setting
3. Click on noise reduction and select NOAA APT
4. Choose the frequency of the satellite you want to receive  
5. Make sure audio is selected under the recorder tab


### orbitron
#### link : https://www.stoff.pl/

### rtl-sdr/airspy;SDR (legacy)
#### link : https://airspy.com/download/
#### documentation : https://airspy.com/downloads/SDRSharp_Big_Book_v5.5.pdf

##### installation: 
The first step is to download the latest release of sdrsharp(**sdrsharp-x86.zip**) from the [airspy website](https://airspy.com/download/) unzip the folder and place it somewhere on your pc. 
If this is the first time you are installing the SDR RTL software execute **install-rtlsdr.bat**. 
**install-rtlsdr.bat** will install the necessary drivers. 

Now you can connect the rtl-sdr dongle to your computer, but it wont recognize it just jet. It still needs an other driver. In the SDR#(sharp) map you wil find **zadig.exe** start the program and check the top four options under the options menu. select bulk-In interface (interface 0) and make sure the **usb id  is 0BDA 2838 00** then click Install Driver. 

now you can launch *SDRSharp.exe*, open the hamburger menu and select source then click on RTL-SDR USB. 

rtl-sdr drivers :https://github.com/rtlsdrblog/rtl-sdr-blog/releases (if you want to update, *the drivers are included with sdrsharp*)

### Wxtolmg (legacy/advanced)
#### link : https://www.wraase.de/wxtoimg/
Satelite imgage decoder

### VB-audio
#### link : https://vb-audio.com/Cable/

### N2YO
#### link: https://www.n2yo.com/




