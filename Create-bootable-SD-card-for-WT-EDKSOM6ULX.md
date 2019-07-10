
# 1.Download prebuild files
* **For WT-SOM6ULX-Y2-D256N256- version**

   Make a working directory:  
   `mkdir do_sdcard_boot`  
   `cd do_sdcard_boot`  
   Download zImage,dtb and u-boot:  
   `wget https://raw.githubusercontent.com/industio/WT-EDKSOM6ULX-Linux/master/IMAGE/sdcard-boot/zImage`  
   `wget https://raw.githubusercontent.com/industio/WT-EDKSOM6ULX-Linux/master/IMAGE/sdcard-boot/imx6ull-14x14-edk.dtb`  
   `wget https://raw.githubusercontent.com/industio/WT-EDKSOM6ULX-Linux/master/IMAGE/sdcard-boot/u-boot.imx-sd`  
   Download rootfs:  
   `wget https://github.com/industio/WT_EVK6ULX/raw/master/ROOTFS/rootfs.tar.bz2`  
   Download script:  
   `wget https://raw.githubusercontent.com/industio/WT-EDKSOM6ULX-Linux/master/SCRIPTS/mk_sdcard_update_nand.sh` 
 

# 2.Create bootable SD card for Nand Flash version SOM  
* **For WT-SOM6ULX-Y2-D256N256- version**  

   Run download commands on Ubuntu:  
   `sudo fdisk -l `     #check the sd card's device name  ,for example /dev/sdb  
   To ensure that the sd card is not automatically mounted to the system, first execute the following command:  
   `sudo umount /dev/sdb`  
   `sudo umount /dev/sdb1 `  
   `sudo umount /dev/sdb2 `  
   Run the script:    
   `sudo ./mk_sdcard_update_nand.sh  /dev/sdb   `  
   Type y and press Enter , waiting for completion   
   If “read: Illegal option -t” error occured, please run the following command and retry:   
   `sudo bash ./mk_sdcard_update_nand.sh`   

  **Note:** 
  1. The SD card needs to use root privileges, and will delete all the contents of the SD card, so the device node      of   the SD card must not be mistaken!
  2. The FAT partition of the default SD card is only 500MB. If the content of the SD card is large, you can adjust the partition size, modify the FAT size, and modify the FAT_SIZE in the corresponding script.  

  


# 3.Boot from SD card  
   Insert the SD card into the SD card slot (J15) and short the J2 before powering on.
   
 





