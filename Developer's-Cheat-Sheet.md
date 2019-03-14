## Version Bump

To version bump, refer to these lines of code showing where the version number in the app is derived from:

https://github.com/Bit-Nation/BITNATION-Pangea-mobile/blob/df9152a9ecca1d336596aca536f6d3ff5f44fca6/ios/Pangea/Info.plist#L24

https://github.com/Bit-Nation/BITNATION-Pangea-mobile/blob/df9152a9ecca1d336596aca536f6d3ff5f44fca6/android/app/build.gradle#L112

https://github.com/Bit-Nation/BITNATION-Pangea-mobile/blob/df9152a9ecca1d336596aca536f6d3ff5f44fca6/package.json#L3

### VersionCode

You also need a VersionCode to be at least one integer value higher than what is currently on the play/app store. These are not necessarily committed to the repo when they are set, so may have to set it manually while building the final release. 

https://github.com/Bit-Nation/BITNATION-Pangea-mobile/blob/df9152a9ecca1d336596aca536f6d3ff5f44fca6/android/app/build.gradle#L111

https://github.com/Bit-Nation/BITNATION-Pangea-mobile/blob/df9152a9ecca1d336596aca536f6d3ff5f44fca6/ios/Pangea/Info.plist#L28