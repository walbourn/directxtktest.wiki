This is a repository for the test suite for _DirectX Tool Kit for DirectX 11_ on [GitHub](https://github.com/Microsoft/DirectXTK).

# Setup

* `cd mypath`
* `git clone https://github.com/Microsoft/DirectXTK.git`
* `cd DirectXTK`
* `git clone https://github.com/walbourn/directxtktest.git Tests`

# Coverage

## DirectXTK_Tests_Desktop_2013, DirectXTK_Tests_Desktop_2015

These cover the entire library for Windows desktop (aka Windows classic) including _DirectXTK for Audio_ using XAudio 2.8.

## DirectXTK_Tests_Desktop_2010_DXSDK, DirectXTK_Tests_Desktop_2012_DXSDK, DirectXTK_Tests_Desktop_2013_DXSDK, DirectXTK_Tests_Desktop_2015_DXSDK

These cover just _DirectXTK for Audio_ using XAudio 2.7 for down-level support on Windows 7 which requires the legacy DirectX SDK to build, and the legacy DXSETUP to deploy the required DLL.

## DirectXTK_Tests_Desktop_2015_Win10

This covers the GamePad component which uses the Windows 10 ``Windows.Gaming.Input`` WinRT API, as well as _DirectXTK for Audio_ using XAudio 2.9 for Windows desktop (aka Windows classic).

## DirectXTK_Tests_Windows10

This covers GamePad, Keyboard, and Mouse when using the WinRT APIs as well as graphics components for Universal Windows Platform (UWP) apps.

## Xbox One
This repo does contains the Xbox One XDK test artifacts, but building them requires access to the [Xbox One XDK](https://developer.xboxlive.com/). See the [wiki](https://github.com/Microsoft/DirectXTK/wiki/DirectXTK#xbox-one-xdk) for details on building the required shaders.
