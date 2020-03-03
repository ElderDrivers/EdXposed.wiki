### [ZH_CN: 构建](https://github.com/ElderDrivers/EdXposed/wiki/%E6%9E%84%E5%BB%BA)

## Build Requirements

Android NDK (add the directory with `ndk-build` to `PATH`)

The zip executable for Windows can be downloaded from [here](http://gnuwin32.sourceforge.net/packages/zip.htm)

## Build

Execute task `:edxp-core:zip[Yahfa|Sandhook]Release` to build flashable zip for **corresponding variant**.

The built file will be under `edxp-core/release/` folder.

## Online Build(CI)

Edxposed has configured the configuration of [AppVeyor CI](https://ci.appveyor.com/), you can fork EdXposed and authorize AppVeyor to access your GitHub account, then start a new build with default configuration.