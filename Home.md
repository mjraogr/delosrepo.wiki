Welcome to the delosrepo wiki!

MIUI PATCHROM GUIDE BY MJ ROSA

Libs: instale antes do repo

1 - INSTALLING LIBS

IMPORTANT PACKAGES
sudo apt-get update && sudo apt-get install apktool vim android-tools curl repo
Depending of LINUX distro will need to install apktool manually ( use the package auto installer bash /script.sh) CAN BE FOUND ON XDA-DEVELOPERS

ALL LIBS
sudo apt-get install bison build-essential curl flex git git-core gnupg gperf libesd0-dev liblz4-tool libncurses5-dev libsdl1.2-dev libwxgtk2.8-dev libxml2 libxml2-utils lzop openjdk-7-jdk openjdk-7-jre pngcrush schedtool squashfs-tools xsltproc zip zlib1g-dev gcc-multilib g++-multilib libc6-dev-i386 lib32ncurses5-dev x11proto-core-dev libx11-dev lib32z-dev ccache libgl1-mesa-dev unzip lib32readline-gplv2-dev lib32z1-dev make python-networkx zlib1g-dev:i386 phablet-tools

Patchrom Libs that works (que funcionam) at linux Ubuntu 16.04,17 and Mint, Fedora ...

sudo apt-get install bison build-essential curl flex git git-core gnupg gperf libesd0-dev liblz4-tool libncurses5-dev libsdl1.2-dev libxml2 libxml2-utils lzop pngcrush schedtool squashfs-tools xsltproc zip zlib1g-dev gcc-multilib g++-multilib libc6-dev-i386 lib32ncurses5-dev x11proto-core-dev libx11-dev lib32z-dev ccache libgl1-mesa-dev unzip lib32z1-dev make python-networkx zlib1g-dev:i386 phablet-tools

2 - INSTALLING JDK JAVA 

$ sudo add-apt-repository ppa:webupd8team/java
$ sudo apt-get update
$ sudo apt-get install oracle-java7-installer  or sudo apt-get install oracle-java8-installer or sudo apt-get install oracle-java9-installer 
$ java -version 

mv java-version_folder /usr/lib/jvm if you flash tar.gz

now open ~/.bashrc and fix path 

IMPORTANT: Patchrom kk need Oracle JDK 7 so pick manual on Oracle homepage  http://download.gwava.com/download.php?product=jvm6&version=versions

3 - INSTALLING SDK

http://developer.android.com/sdk/installing.html

create a folder name on /home directory  "android-sdk-linux" and extract zip instead run tool/android

Best option : Use Android Studio package (is better) install and configure custom mode to set android-sdk patches

EDITORS 
gedit ~/.bashrc
vim ~/.bashrc
xed ~/.bashrc

A-Put This Two Lines On top Of .bashrc and save file
 
export PATH=${PATH}:~/android-sdk-linux/tools
export PATH=${PATH}:~/android-sdk-linux/platform-tools

run the bashrc to fix
$ source ~/.bashrc
 
4-  GIT / REPO CONFIGURE

-Fast Forward commands just copy and paste except github email and username
 
 a)git config --global user.email "followed by email linked with github"
 b)git config --global user.name "followed by username of github account"
 c)mkdir -p ~/bin
 d)PATH=~/bin:$PATH
 e)cd ~/bin
 f) curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
 g)chmod a+x ~/bin/repo
 
5-MI patchrom Repository CONFIG

link Marshmallow or KK branch
  
  repo init -u git://github.com/MiCode/patchrom.git -b marshmallow
  repo init -u git://github.com/MiCode/patchrom.git -b miui-7 -m android-4.4.4.xml
 
6-Download Scripts zip and extract all scripts into device folder
  make sure to edit makefile and releasetool.py script as per your device(name and dpi etc)

Go back to /home/bin to continue (volte pra o diretorio "/bin" e crie o "/patchrom" folder)

$    mkdir patchrom
$    cd patchrom
$    repo init -u git://github.com/MiCode/patchrom.git -b miui-7 -m android-4.4.4.xml
$    repo init -u git://github.com/MiCode/patchrom.git -b miui-7 -m android-4.4.4.xml

7 -SYNCING MI CODE (agora vamos sincronizar)

$   repo sync

7 - EXTRACT STOCKROM
 
To Pull file in recovery mode Use This Command (got it from Mi Patchrom git)
    
$    mkdir devicename  ( cria seu device folder)
$    cd devicename

ADB CONNECTING make sure that the android-tools are present ( libs step)
check developer options and set adb debuging

$    adb device
$    adb reboot recovery ( caso queira conecte o aparelho ja no modo recovery)
 
$  ../tools/releasetools/ota_target_from_phone -r

$   gedit makefile  (USE THE FILES INDICATE ON THE 6 STEP)

8 -  DECOMPILE STOCK ROM

$   make workspace

IF WILL USE DECOMPILE FRAMEWORK MODES DONT TYPE "MAKE WORKSPACE" AND PUT FOLDERS BELOW ON DEVICE FOLDER
framework-res
framework.jar.out
framework2.jar.out
services.jar.out
android.policy.jar.out 
telephony-common.jar.out  

HOW TO DECOMPILE FILES??

1)First check apktool installation 
2)Put framework apk of your stock rom on device folder and start terminal 
3)$ apktool if framework-res.apk  ( you can check framework installed correctly in your /home/username/apktool/1-framework

Illustration example decompiling service.jar file
$ apktool d services.jar
 02:25:47 up  7:00,  1 user,  load average: 1,12, 0,93, 0,93
USUÁRIO TTY      DE               LOGIN@   IDLE   JCPU   PCPU WHAT
mjr      tty8     :0               19:29    7:00m 15:06   0.64s mate-session
I: Using Apktool 2.0.2-dirty on services.jar
I: Baksmaling classes.dex...
I: Copying assets and libs...
I: Copying unknown files...
I: Copying original files...


RESTART PROCESS BY PATCHROM FOLDER (caso decompile o framework comece daqui o repo senao use somente cd patchrom)

$    . build/envsetup.sh  "or" source build/envsetup.sh
$   cd devicename
$   make firstpatch

Now go ahead fix all path rejections indicates on temp folder 

$   make secondpatch
Now go ahead fix again case necessary the lastest rejections

STARTING BUILD 
BEFORE THIS STEP BOOT.IMG MUST BE ADAPTED AND EDITED TO BUILD MIUI
    make fullota
    make zipfile

NOW YOUR MIUI ROM IS COMPLETE TO FLASH ON DEVICE

    make clean ou make clear to remake fullota

https://forum.xda-developers.com/android/software/guide-build-port-miui-rom-to-device-t3250984
https://github.com/MiCode/patchrom
http://en.miui.com/thread-9630-1-1.html


Boot  (use the patchrom to decompile ramdisk)

unpack
./tools/unpackbootimg -i boot.img
    mkdir ramdisk
    cd ramdisk
    gzip -dc ../boot.img-ramdisk.gz | cpio -i

repacking
    cd ..
    ./tools/mkbootfs ./ramdisk | gzip > ramdisk-new.gz

creating a img
./tools/mkbootimg --cmdline ‘console=ttyDCC0 androidboot.hardware=xxx’--kernel boot.img-kernel --ramdisk ramdisk-new.gz --base 0x00200000 --pagesize4096 -o boot-new.img

check de stock odex
adb shell ls /system/framework
===========================================

comandos logcat

adb logcat
adb logcat tag:* *:S 
adb logcat 
