# Setting up the environment

## All platforms

Software packages:

[KTX-Software](https://github.com/KhronosGroup/KTX-Software)

### Linux (Debian)

```
wget https://github.com/KhronosGroup/KTX-Software/releases/download/v4.3.2/KTX-Software-4.3.2-Linux-arm64.deb && \
sudo dpkg -i KTX-Software-4.3.2-Linux-arm64.deb
```

## Windows

TODO

## Linux (Debian)

Software packages:

```
sudo apt install \
glslang-tools \
libx11-dev \
libgl1-mesa-dev \
libglu1-mesa-dev \
libxrender-dev
```

If selected graphics system is Vulkan:
```
sudo apt install \
libvulkan-dev \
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
