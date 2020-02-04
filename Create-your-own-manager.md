### [ZH_CN: 创建自己的管理器](https://github.com/ElderDrivers/EdXposed/wiki/%E5%88%9B%E5%BB%BA%E8%87%AA%E5%B7%B1%E7%9A%84%E7%AE%A1%E7%90%86%E5%99%A8)

## Introduction

EdXposed need a companion application to work properly.

Our companion application is named EdXposed Manager, and open source with GPL-v3.0 licence.

Link: [https://github.com/ElderDrivers/EdXposedManager](https://github.com/ElderDrivers/EdXposedManager)

You can fork and modify it at will, or you can create your own companion application, but you need to follow these rules.

## Rules

- Open source with GPL-v3.0 (Even if you don't fork our companion application)
- Package name is `org.meowcat.edxposed.manager` or `de.robv.android.xposed.installer` (Otherwise EdXposed will not recognize your companion application)
- Application name is `EdXposed Manager`
- Support any online CI (You can use [AppVeyor CI](https://ci.appveyor.com/) or other online CI)

## Release

If your app meets the above rules and works properly, please create a issue in [https://github.com/ElderDrivers/EdXposedManager/issues](https://github.com/ElderDrivers/EdXposedManager/issues), use `[CompanionRequest]` prefix in issue title, and provide your companion application's source repository url.

I will send an APK using my signature under the issue. (Other signatures will not be installed by normal methods)

All updates require a new request to ensure that there is no malicious code.