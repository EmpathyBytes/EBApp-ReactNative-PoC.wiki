Currently this project has only been tested on Android. 

## Android (Release)
1. Go to the root of your project and run this command
```
npx react-native bundle --platform android --dev false --entry-file index.js --bundle-output android/app/src/main/assets/index.android.bundle --assets-dest android/app/src/main/res
```
If the command fails, citing that `android/app/src/main/assets` does not exist, or a similar error message, go to the directory and create it.


2. CD into the Android folder
```
cd android
```

3. Create the release build
```
./gradlew assembleRelease
```
If the gradle build fails due to a StackOverflowException, go to `android/app/src/main/res` and delete all folders that begin with `drawable-`. Do not delete the `drawable` folder.

4. An APK installer should appear under build outputs in the Android folder (you may need to do some digging through directories to find the exact folder). 
