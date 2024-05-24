### SDR++/SDR-PP
#### link: https://www.sdrpp.org/

#### installation:
download the latest version of *SDR++* and install. 

then download the [RTL-SDR drivers](https://github.com/rtlsdrblog/rtl-sdr-blog/releases )  and put the *rtlstr.dll* in the sdr++/pp install folder. 

Now you can connect the **rtl-sdr dongle** to your computer, but it wont recognize it just jet. It still needs an other driver. download  [zadig](https://zadig.akeo.ie/) start the program and check the top four options under the options menu.[[https://jrmora.com/wp-content/uploads/2024/02/rtl-sdr-install-6.jpg]]
select bulk-In interface (interface 0) and make sure the **usb id  is 0BDA 2838 00** then click Install Driver.
![image](https://github.com/timnoot/antenna/assets/166796529/c3f76eb4-b491-4d07-87f5-2ece743ead6f)
 

#### use:
1. open SDR++ and select RTL-SDR 
2. Select NFM under the radio tab and set the filter to 50 kHz write 50000 in the bandwidth setting
3. Click on noise reduction and select NOAA APT
4. Choose the frequency of the satellite you want to receive  
| Satellite | Frequency    | Mode | Bandwidth | Polarisation |
| --------- | ------------ | ---- | --------- | ------------ |
| NOAA 15   | 137.62 MHz   | FM   | 50 kHz    | RHCP         |
| NOAA 18   | 137.9125 MHz | FM   | 50 kHz    | RHCP         |
| NOAA 19   | 137.1 MHz    | FM   | 50 kHz    | RHCP         |

5. Make sure **audio** is selected under the recorder tab
![image](https://imgur.com/XewPU1V)

Once you have selected the frequency you want to receive and press record.

 #### The next step is to decode the audio file into a picture with [[satdump]]