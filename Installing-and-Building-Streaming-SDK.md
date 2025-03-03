# Installing and Building Streaming SDK
## Clone the Git Repo

Clone the Streaming SDK Git repo along with its dependencies using the following command:
```
git clone --recurse-submodules https://github.com/GPUOpen-LibrariesAndSDKs/StreamingSDK.git
```
This would clone the Streaming SDK repo and pull [AMF](https://github.com/GPUOpen-LibrariesAndSDKs/AMF.git) and [MbedTLS](https://github.com/Mbed-TLS/mbedtls) submodules. Pre-compiled Ffmpeg DLLs/shared libraries are located in the AMF repo under [Thirdparty/ffmpeg](https://github.com/GPUOpen-LibrariesAndSDKs/AMF/tree/master/Thirdparty/ffmpeg/ffmpeg), so including Ffmpeg as a separate submodule is unnecessary. The Ffmpeg libraries contain code compiled for various platforms taken straight from [Ffmpeg Github repo](https://github.com/FFmpeg/FFmpeg) **without any modifications**.

To update an existing clone to the latest version use the following command:
```
git pull --recurse-submodules
```
## Build Streaming SDK Libraries and Samples
Streaming SDK uses Cmake as the build system. CMake creates projects for various build systems and calls them behind the scene depending on your target platform. Follow the instructions below for the respective operating system to build AMD Interactive Streaming SDK and its samples.
### Build AMD Interactive Streaming SDK for Windows
On Windows we build it using [Microsoft Visual Studio](https://visualstudio.microsoft.com/vs/community/) or [Visual Studio Code](https://code.visualstudio.com/). You can also build it using [Visual Studio Code](https://code.visualstudio.com/) with the [C/C++ extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools). Make sure that you have Cmake installed.

AMF also depends on these prerequisites:
- The latest [Vulkan SDK](https://vulkan.lunarg.com/sdk/home)
- [Windows SDK*](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/) version 10.0.26100.0 (Windows only)
- [OCL SDK Lite](https://github.com/GPUOpen-LibrariesAndSDKs/OCL-SDK/releases/download/1.0/OCL_SDK_Light_AMD.exe)

Once the Git repository has been cloned, open the StreamingSDK folder in Visual Studio or Visual Studio Code and build the entire project. This will build the Streaming SDK library, its dependencies and [sample applications](Sample-Applications).

On Windows Streaming SDK can be built using Visual Studio 2022.

In Visual Studio set the 'CMake configuration file' option under *Tools->Options...->CMake->General* to *Never Use CMake Presets*.

**NOTE:** Streaming SDK uses the Windows SDK version which is the latest at the time of posting. It is possible, however, that by the time you clone the Streaming SDK repo, Microsoft might post a newer version of Windows SDK. If the current version of Windows SDK differs from the specified above, edit the root *CMakeLists.txt* file and change the value of the *WINDOWS_SDK_VERSION* variable to match the version of Windows SDK you have installed.

### Writing Your Own Streaming Applications With AMD Interactive Streaming SDK
Streaming SDK is an open source project, hence binaries can always be compiled from source and therefore ABI compatibility between different versions of Streaming SDK does not need to be maintained. We will make every effort to maintain consistency of the API between versions, however circumstances justifying some API changes may arise in the future.

We also highly recommend to include Streaming SDK repository as a Git submodule of your project's repository rather than cloning Streaming SDK and adding your application directly to it. This will make updates of Streaming SDK easier to handle in the future, as we fix bugs and add new functionality and platforms.