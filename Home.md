xiaokaicBookPro:BuriedPointSDK xiaokai$ git tag -a 0.1.3 -m '0.1.3'
xiaokaicBookPro:BuriedPointSDK xiaokai$ git push --tags
Enumerating objects: 1, done.
Counting objects: 100% (1/1), done.
Writing objects: 100% (1/1), 152 bytes | 152.00 KiB/s, done.
Total 1 (delta 0), reused 0 (delta 0)
To github.com:kaige1123/BuriedPointSDK.git
 * [new tag]         0.1.3 -> 0.1.3
xiaokaicBookPro:BuriedPointSDK xiaokai$ git push --tags
Everything up-to-date
xiaokaicBookPro:BuriedPointSDK xiaokai$ pod trunk register '948158677@qq.com' 'kaige1123' --description='mac pro'
[!] Please verify the session by clicking the link in the verification email that has been sent to 948158677@qq.com
xiaokaicBookPro:BuriedPointSDK xiaokai$ pod trunk push BuriedPointSDK.podspec --allow-warnings
Updating spec repo `trunk`

CocoaPods 1.10.0.beta.1 is available.
To update use: `sudo gem install cocoapods --pre`
[!] This is a test version we'd love you to try.

For more information, see https://blog.cocoapods.org and the CHANGELOG for this version at https://github.com/CocoaPods/CocoaPods/releases/tag/1.10.0.beta.1

Validating podspec
 -> BuriedPointSDK (0.1.3)
    - WARN  | summary: The summary is not meaningful.
    - NOTE  | xcodebuild:  note: Using new build system
    - NOTE  | [iOS] xcodebuild:  note: Planning build
    - NOTE  | [iOS] xcodebuild:  note: Constructing build description
    - NOTE  | [iOS] xcodebuild:  warning: Skipping code signing because the target does not have an Info.plist file and one is not being generated automatically. (in target 'App' from project 'App')
    - NOTE  | [iOS] xcodebuild:  note: Execution policy exception registration failed and was skipped: Error Domain=NSPOSIXErrorDomain Code=1 "Operation not permitted" (in target 'BuriedPointSDK-BuriedPointSDK' from project 'Pods')
    - WARN  | xcodebuild:  BuriedPointSDK/BuriedPointSDK/Classes/SensorsAnalyticsSDK.m:226:17: warning: method definition for 'canHandleURL:' not found [-Wincomplete-implementation]
    - NOTE  | xcodebuild:  BuriedPointSDK/BuriedPointSDK/Classes/SensorsAnalyticsSDK.h:762:1: note: method 'canHandleURL:' declared here
    - WARN  | xcodebuild:  BuriedPointSDK/BuriedPointSDK/Classes/SensorsAnalyticsSDK.m:226:17: warning: method definition for 'handleSchemeUrl:' not found [-Wincomplete-implementation]
    - NOTE  | xcodebuild:  BuriedPointSDK/BuriedPointSDK/Classes/SensorsAnalyticsSDK.h:828:1: note: method 'handleSchemeUrl:' declared here
    - NOTE  | [iOS] xcodebuild:  note: Execution policy exception registration failed and was skipped: Error Domain=NSPOSIXErrorDomain Code=1 "Operation not permitted" (in target 'BuriedPointSDK' from project 'Pods')
    - NOTE  | [iOS] xcodebuild:  note: Execution policy exception registration failed and was skipped: Error Domain=NSPOSIXErrorDomain Code=1 "Operation not permitted" (in target 'Pods-App' from project 'Pods')
    - NOTE  | [iOS] xcodebuild:  note: Execution policy exception registration failed and was skipped: Error Domain=NSPOSIXErrorDomain Code=1 "Operation not permitted" (in target 'App' from project 'App')

Updating spec repo `trunk`

CocoaPods 1.10.0.beta.1 is available.
To update use: `sudo gem install cocoapods --pre`
[!] This is a test version we'd love you to try.

For more information, see https://blog.cocoapods.org and the CHANGELOG for this version at https://github.com/CocoaPods/CocoaPods/releases/tag/1.10.0.beta.1


--------------------------------------------------------------------------------
 🎉  Congrats

 🚀  BuriedPointSDK (0.1.3) successfully published
 📅  August 3rd, 02:58
 🌎  https://cocoapods.org/pods/BuriedPointSDK
 👍  Tell your friends!
--------------------------------------------------------------------------------
xiaokaicBookPro:BuriedPointSDK xiaokai$ pod search BuriedPointSDK
xiaokaicBookPro:BuriedPointSDK xiaokai$ 


-> BuriedPointSDK (0.1.2)
   A short description of BuriedPointSDK.
   pod 'BuriedPointSDK', '~> 0.1.2'
   - Homepage: https://github.com/kaige1123/BuriedPointSDK
   - Source:   https://github.com/kaige1123/BuriedPointSDK.git
   - Versions: 0.1.2, 0.1.1, 0.1.0 [trunk repo]


