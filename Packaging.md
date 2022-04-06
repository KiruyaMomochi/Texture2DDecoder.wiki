# Packaging

The best reference package I can find is [SkiaSharp.NativeAssets.\*](https://www.nuget.org/packages?q=SkiaSharp.NativeAssets).

We use [SDK-style](https://docs.microsoft.com/en-us/nuget/resources/check-project-format) project to create a packge. After setting some properties like:
```xml
<PropertyGroup>
    <PackageId>Kyaru.Texture2DDecoder.$(MSBuildProjectName)</PackageId>
    <Version>1.0.0</Version>
    <Authors>Kiruya Momochi</Authors>
</PropertyGroup>
```
We can use `dotnet pack -c Release` to create a package.

> See [Create a package (dotnet)](https://docs.microsoft.com/en-us/nuget/create-packages/creating-a-package-dotnet-cli]) for details.

The package reference is automatically added according to the project reference. By default, when you use ProjectReference to Reference Project A into Project B under new-sdk project, it actually views the Project A [as a nuget dependency](https://stackoverflow.com/questions/65800918/how-do-i-specify-a-project-reference-as-a-nuget-package-reference-when-publishin).

## Bundle Native libraies into a Package

Native dll's are platform-specific, we identify their target platform by **runtime identifier**, or `RID` in short. For most platform, just putting native libraries under `runtimes/<RID>/native/`. .NET can magically find them. 

- For explanation of RID, see [.NET RID Catalog](https://docs.microsoft.com/en-us/dotnet/core/rid-catalog). It also explains dependency about different RIDs and a [full RID list](https://github.com/dotnet/runtime/blob/main/src/libraries/Microsoft.NETCore.Platforms/src/runtime.json).
- `runtimes/<RID>` is called *architecture-specific folders*. See [Support multiple .NET versions](https://docs.microsoft.com/en-us/nuget/create-packages/supporting-multiple-target-frameworks#architecture-specific-folders) and [Nuget/Hone#8623](https://github.com/NuGet/Home/issues/8623) 
- If you try to mix the native NuGet's architecture with a lib folder containing some managed libraries, [**it wll not work**](https://stackoverflow.com/a/40652794/5509659).

> When it works, you can find path of library in [`<AssemblyName>.deps.json`](https://natemcmaster.com/blog/2017/12/21/netcore-primitives/).

### Xamarin

Use the same method as above.

Lots of resources on Internet says that you need to add `NativeReference` item for iOS, or add `AndroidNativeLibrary` item for Android. But after [xamarin/xamarin-macios#11667](https://github.com/xamarin/xamarin-macios/issues/11667) and [xamarin/xamarin-android#5432](https://github.com/xamarin/xamarin-android/issues/5432), it is no longer necessary. 

iOS may need to use static library or framework, or the app may not be able to uploaded to App Store. When using static library, the path parameter in the *DllImport* attribute [needs to use the special name](https://docs.microsoft.com/en-us/xamarin/ios/platform/native-interop#static-libraries) `__Internal` as opposed to the path name.

- *item* is a MSBuild term. It can have conditions and metadata. See [MSBuild Items](https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild-items).

XMLs below are kept for reference.

#### Android `NativeReference`

```xml
<AndroidNativeLibrary Include="$(MSBuildThisFileDirectory)../runtimes/android-arm/native/libTexture2DDecoderNative.so">
    <Link>runtimes/android-arm64/libTexture2DDecoderNative.so</Link>
    <Abi>armeabi-v7a</Abi>
</AndroidNativeLibrary>
```

#### iOS `NativeReference`

```xml
<NativeReference Include="$(MSBuildThisFileDirectory)../runtimes/ios/libTexture2DDecoderNative.dylib">
    <Kind>Dynamic</Kind> <!--Static, Framework-->
    <SmartLink>False</SmartLink>
</NativeReference>
```

### WebAssembly

Generally, any portable native code can be used as a native dependency with Blazor WebAssembly. You can add native dependencies to C/C++ code or code previously compiled using Emscripten:

- Object files (`.o`)
- Archive files (`.a`)
- Bitcode (`.bc`)
- Standalone WebAssembly modules (`.wasm`)

Use same method to bundle it, but WebAssembly-specific dependencies aren't referenced automatically and must be referenced manually as `NativeFileReferences` item. See [Package native dependencies in a NuGet package](https://docs.microsoft.com/en-us/aspnet/core/blazor/webassembly-native-dependencies?view=aspnetcore-6.0#package-native-dependencies-in-a-nuget-package).

.NET runtime will not try to prepending `lib`, so our library name should be **excatly same** as name used in `DllImport`. In other words, only following two usage works:

| Library name | DllImport |
| ------------ | -------- |
| `libfoo.a` | `DllImport("libfoo")` |
| `foo.a` | `DllImport("foo")` |

## MSBuild

All these packages have many common properties like `Authors` or `RepositoryUrl`. Therefore, we merge them from [Directory.Build.props/targets](https://docs.microsoft.com/en-us/visualstudio/msbuild/customize-your-build).

We also simplify project name so `Android.csproj` will make a `Kyaru.Texture2DDecoder.Android` package. where `Android.csproj`, `Android.targets` and any files under `Android/` will be included in package under `build/`.

> It's possible because of [MSBuild well-known item metadata](https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild-well-known-item-metadata).

### Choose between adding properties to a .props or .targets file

See <https://docs.microsoft.com/en-us/visualstudio/msbuild/customize-your-build?view=vs-2022>

Include items in .props files (conditioned on a property). All properties are considered before any item, so user-project property customizations get picked up, and this gives the user's project the opportunity to Remove or Update any item brought in by the import.

## References

- [Writing cross platform P/Invoke code - Microsoft Docs](https://docs.microsoft.com/en-us/dotnet/standard/native-interop/cross-platform)

- [DllImport クロスプラットフォーム nuget パッケージ作成方法(unitypackage もあるよ！)](https://qiita.com/TNaruto/items/ac36d87fed07e80ee8be) has a good explanation, but content related to Xamarin is outdated.

- https://github.com/dotnet/runtime/issues/11404

- https://github.com/dotnet/runtime/discussions/65420

- https://github.com/dotnet/sdk/issues/16381