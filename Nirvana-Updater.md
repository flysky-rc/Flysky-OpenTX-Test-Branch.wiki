|                                                              |                 |
| ------------------------------------------------------------ | --------------- |
| ![](https://raw.githubusercontent.com/open-flysky/Flysky-OpenTX-Test-Branch/chevy/NV14-flysky/doc/Pictures/10000201000005DC000002BA26E48F2CBFCCB732.png) | ## **Nirvana Updater** |

In order to update the Nirvana to the latest Flysky Firmware please
download and run the NV14 Updater from the flyksky github
[*https://github.com/open-flysky/NV14-updater/releases*](https://github.com/open-flysky/NV14-updater/releases)
select the zip that corresponds with the windows operating system you
are running. 

<table>
<tbody>
<tr class="odd">
<td><p>Note: If you have models stored or changes to the configuration it’s important that you backup the contents on the SDcard. If not, then go to the next steps and disregard this paragraph. </p>
<p>To backup the SDcard you can either remove the SD card, by removing the lanyard loop and insert it into a computer or connect a usb cable to the port on the top of the Nirvana (while its on). A window will pop up, select storage and a drive will be mapped to the SDcard on your computer. </p></td>
</tr>
</tbody>
</table>

Unzip and run the NV14-updater.exe and a window will pop up. Windows
User account control, might ask you for permission to run the file.
Proceed by clicking yes.

![](https://raw.githubusercontent.com/open-flysky/Flysky-OpenTX-Test-Branch/chevy/NV14-flysky/doc/Pictures/100002010000021C00000187B19EFB3974B4E6B9.png)

Click on the drop down indicated as ---SELECT--- to choose the firmware.

You can either download the firmware and flash it manually or flash it
within the updater.

![](https://raw.githubusercontent.com/open-flysky/Flysky-OpenTX-Test-Branch/chevy/NV14-flysky/doc/Pictures/10000000000002120000018637B701A918806A4A.jpg)

If you are sure that you have your SDcard contents backed up. Select
Flash (latest firmware by date) and click on the blue “Download
firmware” button. Then click on “Start Update”

At this moment you will see this screen below. The NV14 Updater is now
waiting for the Nirvana to be put into DFU mode.

![](https://raw.githubusercontent.com/open-flysky/Flysky-OpenTX-Test-Branch/chevy/NV14-flysky/doc/Pictures/1000020100000215000001861FA6CF235ACD7213.png)

Turn off the Nirvana and plug in the micro usb from the device to the
computer.

Next grab a 2.5mm hex and remove the lanyard loop situated on the bottom
to gain access to the DFU button; which is located inside the hole on
the top. (Be careful not to insert anything into the bottom hole. It
will damage the Nirvana)

![](https://raw.githubusercontent.com/open-flysky/Flysky-OpenTX-Test-Branch/chevy/NV14-flysky/doc/Pictures/1000000000000111000001519E24CE48A1726007.png)

Insert a small driver or toothpick into the top hole while pressing and
holding the two power buttons on the front. 

The Nirvana will turn on and enter DFU mode. Nothing on the device
screen will come up at this time, please turn to the computer that has
the NV14 Updater running to proceed.

The Updater should go through the process of updating the firmware.

Follow the onscreen prompts.

Next we will download and update the SDcard contents.

Go back to the updater and select the “Download SD Card image” and click
“Download archive”. You’ll be prompted to save the SD card somewhere.
Save it on the desktop or somewhere that is easily accessible. Right
click on the file to extract. 

![](https://raw.githubusercontent.com/open-flysky/Flysky-OpenTX-Test-Branch/chevy/NV14-flysky/doc/Pictures/10000201000002140000018577FFC610EC7EA25D.png)

Connect the Nirvana to the computer via USB and turn it on. Tap storage
to gain access to the SDcard.

For a fresh install of the SDcard delete the contents on the Nirvana,
highlight, copy and paste the contents from the unzipped files to the
Nirvana

![](https://raw.githubusercontent.com/open-flysky/Flysky-OpenTX-Test-Branch/chevy/NV14-flysky/doc/Pictures/10000201000002790000016414276F1E2F86EFFC.png)

If you have models or sounds that you have previously added feel free to
copy those over. If you are coming from a different firmware it might be
best to start with new models. 

Sidenote: The alternative way to flash is to download the firmware.
(Must be on the latest Flysky firmware.) Turn it on while holding both
trims moved to the center to see this menu below.

![](https://raw.githubusercontent.com/open-flysky/Flysky-OpenTX-Test-Branch/chevy/NV14-flysky/doc/Pictures/1000000000000753000009C44485EAE9BB923EBC.jpg)

Plug in a USB cable it will map the SDcard drive to a computer. 

Go to the Flysky updater and select the latest firmware to download.

Save that file in the SDcard firmware folder.

Turn it off and disconnect the Nirvana from the computer. 

Turn it on while holding both trims moved to the center to see the boot
menu again.

Use the left and right trim buttons to navigate. Right trim up and down
will select items. Press the right trim down to select “Write Firmware”

![](https://raw.githubusercontent.com/open-flysky/Flysky-OpenTX-Test-Branch/chevy/NV14-flysky/doc/Pictures/1000000000000753000009C4B82F702AD6C08845.jpg)

Push and hold the right trim to flash.

After it's done writing the firmware you can push the left trim down to
exit the menu.

Reference documents and links

[**](https://www.flysky-cn.com/nv14)[*FLYSKY NV14
Manual*](https://drive.google.com/file/d/1tMAALioKEyX0uFGDDSdfulFtHywaUt_Y/view)

[*FLYSKY NV14 Quickstart
Guide*](https://drive.google.com/file/d/1v33h6fe4MxxnARp8CpYmplajPVh1zX0b/view?usp=sharing)

[*FLYSKY NV14 Website*](https://www.flysky-cn.com/nv14)

Written by Isham Padron -
[*isham.padron@gmail.com*](mailto:isham.padron@gmail.com) 2019
