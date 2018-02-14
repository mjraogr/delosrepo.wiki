* Java OpenJDK 7 or more recent version installed is necessary to run sdk

open terminal and type the commands below


$ wget http://dl.google.com/android/android-sdk_r20-linux.tgz
$ tar -xvzf android-sdk_r20-linux.tgz
$ cd ~/android-sdk-linux/tools
$ ./android
update all things you wish
$ gedit ~/.bashrc

Add these lines at the very top of the file and save it.
    export PATH=${PATH}:~/android-sdk-linux/tools

    export PATH=${PATH}:~/android-sdk-linux/platform-tools

android avd or use avd-launcher ( search on github)

