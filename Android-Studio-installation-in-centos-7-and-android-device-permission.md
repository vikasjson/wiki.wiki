#### Step 1: Goto Developer android and download the android studio for Linux using below link.
       https://developer.android.com/studio/#downloads

#### Step 2: Go to your directory where the android zip file downloaded and extract the zip file and goto bin directory using below command.
       cd android-studio/bin
#### Step 3: First confirm that 'android.sh' is there in bin folder or not, if there  Run the below command to install the android studio.
       ./studio.sh
#### Step 4: After installing the android studio successfully just download the SDK Platforms for different android versions clicking on SDK Manager in the right upper corner.

#### Step 5: After installing the SDK Platforms create the project.

#### Step 6: If you want to deploy the application to your android device you have to download the 'platform-tools' and need to give the permission to the device. For that just follow the below steps.

#### Step 7: Go to https://developer.android.com and find the 'SDK-tools' for Linux and download the zip file. you can refer the below link also. Sometimes SDK-Tools Location changes so may be in below link you may not found then you have to find in https://developer.android.com and download.
       https://developer.android.com/studio/#command-tools 

#### Step 8: Go to your directory where you downloaded the platforms-tool zip file and extract it and goto platform-tools directory using below command.
       cd /platforms-tools

#### Step 9: Connect your device to PC using USB Cable and run below command.
       ./adb show devices
       This will show your device if its showing No-permission then follows below command. You can refer this video https://www.youtube.com/watch?v=5pAN52P58nc
#### Step 10: Keep Device connected and run below command.
       ./adb kill-server 

#### Step 11: Run the below command and start the server and check your device it will ask some RSA Fingerprint key permission, allow it.
       sudo ./adb start-server
#### Step 12 : Run the below command to check the connected devices.
       ./adb devices

                              Congratulations !! Your device setup with your pc
