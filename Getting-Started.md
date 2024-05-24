# Setting up the environment

## All platforms

Software packages:

[KTX-Software](https://github.com/KhronosGroup/KTX-Software)

## Windows

TODO

## Linux (Debian)

Software packages:

```
glslang-tools
libx11-dev
libgl1-mesa-dev
libglu1-mesa-dev
libxrender-dev
```

If selected graphics system is Vulkan:
```
libvulkan-dev
libspirv-cross-c-shared-dev
```

## Android (Cross-compilation)

Software packages:

```
Android SDK 33
NDK 26.1.10909125
JDK 1.8+
```

Environment variables:
```
ANDROID_HOME = <path_to_sdk>
NDKROOT = <path_to_ndk>
JAVA_HOME = <path_to_jdk>
PATH = ${PATH}:<path_to_adb>
```
