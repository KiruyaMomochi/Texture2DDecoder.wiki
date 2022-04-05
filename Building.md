# Building

We build the project with CMake, a tool to generate project files for a native build system.

## CMake basic usage

[Official tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html)

> It is not a build system, but it generates files that are used by the build system.
> For example, it generates `Makefile` for GNU Make, and `.vcxproj` for Visual Studio.
> Which files are generated depends on *generator* you use. 
> You can get the list of generators by running `cmake --help`.

Using CMake generally includes 3 steps:

1. **Configure**: Generate build files with provided configuration, for a specific build system.
2. **Build**: Ask the build system to build the project.
3. **Install**: Copy the built files to the desired location.

Actually, only the first step is required.
You can build by yourself with `make` or `msbuild`, but CMake can handle all of them.
You can also skip install step, but different build system put output files in different places. Using CMake, it is much easier to use it.

With CMake, it's easy to build for multiple platforms. 
For example, we can build for WebAssembly, iOS, Android, and Linux using same `CMakeLists.txt` file.

## Build native library

It's the most direct one.

### Configure

Use `-B` to specify the build directory, where Makefiles are placed.
For Makefile/Ninja, configure build type by something like `-DCMAKE_BUILD_TYPE=Release` now.

```powershell
# Configure the project

# Windows
> cmake ./Texture2DDecoderNative/ -B ./build/native
-- Building for: Visual Studio 17 2022
-- ...

# Linux
> cmake ./Texture2DDecoderNative/ -B ./build/native -DCMAKE_BUILD_TYPE=Release
-- The C compiler identification is GNU 9.4.0
-- The CXX compiler identification is GNU 9.4.0
-- ...
```

After configuring, you can see the build files in `build/native`.

### Build

Use `--build`, then provide the build directory before.
For Visual Studio/Xcode, configure build type by `--config Release` now.

```powershell
# Build the project

# Windows
> cmake --build ./build/native --config Release
Microsoft (R) Build Engine for .NET Framework 17.2.0-preview-22116-01+7d926d7ab
  Checking Build System
  ...
  Generating Code...
  ...
  Texture2DDecoderNative.vcxproj -> xxx/Debug/Texture2DDecoderNative.dll

# Linux
> cmake --build ./build/native
[ 11%] Building CXX object CMakeFiles/Texture2DDecoderNative.dir/astc.cpp.o
[ 22%] Building CXX object CMakeFiles/Texture2DDecoderNative.dir/atc.cpp.o
...
[100%] Built target Texture2DDecoderNative
```

### Install

Use `--install`, then provide the build directory configured, will copy files to location after `--prefix`.
Specify previous build type by `--config` is optional, but it's recommended to use it.

```powershell
# Install the project

# Windows
> cmake --install ./build/native --prefix ./install/native --config Release
-- Installing: xxx/install/native/lib/Texture2DDecoderNative.lib
-- Installing: xxx/install/native/bin/Texture2DDecoderNative.dll

# Linux
> cmake --install ./build/native --prefix ./install/native --config Release
-- Installing: xxx/install/native/lib/libTexture2DDecoderNative.so
```

## Cross architecture

You can targeting some architecture [without changing toolchain](https://stackoverflow.com/questions/5334095/cmake-multiarchitecture-compilation).

Following options are inserted at configure step.

### Windows

Use `-A` to specify the architecture: `-A Win32`, `-A arm64`. 

This can also be set using environment variable [CMAKE_GENERATOR_PLATFORM](https://cmake.org/cmake/help/latest/variable/CMAKE_GENERATOR_PLATFORM.html).

### Linux

x86: Use `-DCMAKE_CXX_FLAGS=-m32` and `-DCMAKE_C_FLAGS=-m32`.

This feature is provided [by compiler](https://gcc.gnu.org/onlinedocs/gcc/x86-Options.html), not CMake itself.

### macOS

Use `-DCMAKE_OSX_ARCHITECTURES=<arch>`.
Replace *\<arch\>* with architecture likke `x86_64`, `i386` or `arm64`. 

It's also possible to support multiple architectures by setting *\<arch\>* to `x86_64;arm64`.

## Android

There are two approaches to build Android project. One is provided by CMake officially, another is provided by NDK. But NDK is required for both approaches.  

Our Android platform version `ANDROID_PLATFORM` must be at least 17, otherwise `malloc_usable_size` does not exist, as in NDK code:

```c++
/**
 * [malloc_usable_size(3)](http://man7.org/linux/man-pages/man3/malloc_usable_size.3.html)
 * returns the actual size of the given heap block.
 *
 * Available since API level 17.
 */

#if __ANDROID_API__ >= 17
size_t malloc_usable_size(const void* __ptr) __INTRODUCED_IN(17);
#endif /* __ANDROID_API__ >= 17 */
```

### CMake Official

Reference: <https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html#cross-compiling-for-android>

Replace `/path/to/android-ndk` with the path to your Android NDK. If the Android SDK is installed, then the NDK is installed in the SDK directory in `ndk/<version>/` or `ndk-bundle/`.

```bash
cmake Textures2DDecoderNative \
  -DCMAKE_SYSTEM_NAME=Android \
  -DCMAKE_SYSTEM_VERSION=21 \
  -DCMAKE_ANDROID_ARCH_ABI=arm64-v8a \
  -DCMAKE_ANDROID_NDK=/path/to/android-ndk
```

>  Before CMake 3.21, CMake's own workflow is not supported by Android and is often broken with new NDK releases. Starting from CMake 3.21, the implementations are merged. CMake's built-in support has similar behavior to the NDK toolchain file, though variable names differ. Starting from Android NDK r23, the toolchain file will delegate to CMake's built-in support when using CMake 3.21 or later. See [Issue 463](https://github.com/android/ndk/issues/463) for more information. 

### NDK

Reference: <https://developer.android.com/ndk/guides/cmake>

The toolchain file used for the NDK is located in the NDK at `<NDK>/build/cmake/android.toolchain.cmake`.
We need to set `ANDROID_ABI` and `ANDROID_PLATFORM` when building.

```bash
cmake Textures2DDecoderNative \
  -B./build/android \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-21
  --toolchain /path/to/android-ndk/build/cmake/android.toolchain.cmake
```

## iOS

Reference: <https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html#cross-compiling-for-ios-tvos-or-watchos>

CMake has a built-in support for iOS, tvOS, and watchOS.

```bash
cmake Textures2DDecoderNative \
    -B./build/android \
    -DCMAKE_SYSTEM_NAME=iOS \
    "-DCMAKE_OSX_ARCHITECTURES=arm64;x86_64" \
    -DCMAKE_OSX_DEPLOYMENT_TARGET=9.3 \
    -DCMAKE_XCODE_ATTRIBUTE_ONLY_ACTIVE_ARCH=NO \
    -DCMAKE_IOS_INSTALL_COMBINED=YES \
    -DBUILD_FRAMEWORK=TRUE # or -DBUILD_SHARED_LIBS=FALSE
```

`DCMAKE_OSX_ARCHITECTURES` can contain multiple architectures, separated by semicolons. When using Xcode generator a fat library is created automatically.

`--config` is required in build step.

### Library formats

We can use two library formats in iOS app. One is static library `.a`, another is framework `.framework`. 

Building static library is the same as for other platforms, just provided `-DBUILD_SHARED_LIBS=OFF`.
However, the path parameter in the *DllImport* attribute [needs to use the special name](https://docs.microsoft.com/en-us/xamarin/ios/platform/native-interop#static-libraries) `__Internal` as opposed to the path name.

[Framework](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPFrameworks/Concepts/WhatAreFrameworks.html) is a specific kind of [bundle](https://developer.apple.com/documentation/foundation/bundle), which can contain various files, and can be shared between multiple apps. But framework may bring more overhead than static library.

To build a framework, properties `FRAMEWORK_VERSION` and `MACOSX_FRAMEWORK_IDENTIFIER` should also be specified for target. Find more properties at [CMake Doc](https://cmake.org/cmake/help/latest/prop_tgt/FRAMEWORK.html).

> Static and dylibs can be submitted to the app store but **they MUST be packaged inside of a framework**. \
https://developer.apple.com/forums/thread/125796

> Dynamic libraries outside of a framework bundle, which typically have the file extension .dylib, are not supported on iOS, watchOS, or tvOS, except for the system Swift libraries provided by Xcode. \
https://news.ycombinator.com/item?id=13888038 \
https://developer.apple.com/library/archive/technotes/tn2435/_index.html

### Thin vs. Fat

By default when you build a library, it only contains the code for a specific architecture (*thin*). If you want to use the library on multiple architectures, create a *fat* library using `lipo` tool.

```bash
lipo -create -output lib/libTexture2DDecoderNative.a \
  lib/libTexture2DDecoderNative_arm64.a \
  lib/libTexture2DDecoderNative_armv7.a \
  lib/libTexture2DDecoderNative_i386.a \
  lib/libTexture2DDecoderNative_x86_64.a
```

Then you can check a library's architecture by `lipo -info lib/libTexture2DDecoderNative.a`.

[Xamarin's Doc](https://docs.microsoft.com/en-us/xamarin/cross-platform/macios/native-references?context=xamarin/ios#terminology) has more explanation about these terms.

## Catalyst

I'm not sure if Catalyst is supported by CMake out of the box, maybe this work after specifying target in `CMAKE_CXX_FLAGS`. There is an open issue at [CMake's GitLab](https://gitlab.kitware.com/cmake/cmake/-/issues/20132).

To solve the problem, we will use a custom toolchain file, [ios-cmake](https://github.com/leetal/ios-cmake), and provide it platform by `-DPLATFORM=MAC_CATALYST`:

```bash
cmake Textures2DDecoderNative \
  -B./build/catalyst \
  -DPLATFORM=MAC_CATALYST \
  --toolchain path/to/ios-cmake/ios.toolchain.cmake
```

`--config` is required in build step.

### Problem with new Xcode

Newer versions of Xcode (13.3) has updated target to `14.0`, which is not detected by this toolchain file. To fix this, we need to specify `-DDEPLOYMENT_TARGET=14.0` manually.

### Merging frameworks or libraries

Reference: <https://medium.com/macoclock/how-to-build-and-use-an-xcframework-40e4e7a53e2c>

It's possible to merge x64 and Arm64 frameworks into a [XCFramework](https://help.apple.com/xcode/mac/11.4/#/dev6f6ac218b), with `xcodebuild`:

```bash
xcodebuild -create-xcframework \
    -framework "Foo-1.framework" \
    -framework "Foo-2.framework" \
    -output "xcframeworks/Foo.xcframework"
```

It takes as input all your targeted architectures archives. To archived a library instead of a framework, simply change `-framework` with `-library`.

## WebAssembly

We must build **static** library targeting wasm. We can best to build using .NET built-in Emscripten.
<https://github.com/dotnet/runtime/issues/61600#issuecomment-969130532> may be helpful. `emsdk` version to use can be found at <https://github.com/dotnet/runtime/blob/main/src/mono/wasm/emscripten-version.txt>

The basic steps for building WASM library are

1. Set up emsdk according to https://github.com/emscripten-core/emsdk
2. Replace the cmake configure command with `ecmake cmake`, for example: `ecmake cmake . -Bbuild`

Example: [OpenCvSharp](https://github.com/shimat/opencvsharp/tree/master/nuget).

## Common Build Options

### Shared/Static library

By default, shared library is built. To build static library, use `-DBUILD_SHARED_LIBS=OFF` option.

## Reference

- [cmake-toolchains(7)](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html) everything you need for cross-compiling.

