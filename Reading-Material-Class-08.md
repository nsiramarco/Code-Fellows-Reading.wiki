What is an ISO file?: 

1. What is an ISO File?

    - Also called ISO Image is a single file of an entire CD, DVD or BD. The entire contents of a disc can be precisely duplicated in a single ISO file. 

2. How do you write an ISO file to a CD, DVD, or removable media (like a thumb drive)?

- Disc (Windows) 
    - Blank disc on disc drive
    - Right-click the ISO file and then choose to Burn disc image 
    - pick the disc burner from the Disc burner drop down menu
    - Select Burn to burn the ISO image to the disc
    - when burning is complete, disc will eject and status description will say "The disc image has been successfully burned to disc".
- USB Drive
    - Download and open Rufus (Windows 7, 8, 10, and 11)
    - Insert the USB(make sure it is empty)
    - From Device drop-down menu choose the USB you want to burn the ISO file too.
    - From Boot Selection drop-down make sure Disk or ISO image (Please select) is chosen
    - Choose Select
    - Locate and select the ISO image you want to burn to the USB, then press open to load it into Rufus
    - Under Image option select Standard Windows installation 
    - Leave partition scheme, Target system, File system, and Cluster size options alone
    - (optional) Inside Show advanced format option menu, select Check device for bad blocks
    - Select Start to begin the "burning" of the ISO file to the USB device.
    - Read and warning and continue
    - Wait for Rufus to complete 
    - Once complete windows will display Ready and the USB can be removed

3. How do you create an ISO file?
- For Windows
    - Download BurnAwareFree
    - install BurnAware Free by executing burnaware_free_[version].exe
    - Run BurnAware Free 
    - Select Copy to ISO from the Disc Images column
    - Choose the optical disc drive (CD, DVD, or BD) your plan on using from the drop down at the top of the window
    - Select Browse
    - Navigate to the location you want to write the ISO image file to and give the soon-to-be-made file a name in the File name text box
    - Choose save
    - Insert into the optical drive (CD, DVD, or BD) chosen to create the ISO image. 
    - Select copy
    - Wait for ISO image to be created in the disc
    - Then the ISO creation is completed 
- For macOS and Linux
    - Open Disk Utility. Application > Utilities > Disk Utility
    - File > New Image > Image from [Device Name]
    - Name the new file and pick where to save
    - choose save 
    - when finished select done
    - Once you have the CDR image, you can convert it to ISO with the following command terminal command:
hdiutil convert /path/originalimage.cdr - format UDTO -o /path/convertedimage.iso



4. How do you mount an ISO file?

    - Open the file with a "disc emulator", choose a drivel letter (virtual drive) that the ISO file should represent.
- Free programs for mounting:

    - WinCDEme
    -  Pismo File Mount Audit Package.
    - Windows 10 and 11 has ISO mounting built: right click ISO file and choose mount