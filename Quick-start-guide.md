# Prerequisites

## Ubuntu
Tested on Ubuntu 16.04

### Install the Vulkan driver
Install the Vulkan driver for Intel graphics cards (https://launchpad.net/~canonical-x/+archive/ubuntu/vulkan)
```
sudo apt install vulkan-utils mesa-vulkan-drivers
```

### Install the project's dependencies
```
sudo apt install libassimp-dev libxcb1-dev
```

## Archlinux

### Install the driver
```
pacman -S vulkan-devel vulkan-intel
```

### Install the project's dependencies
```
pacman -S assimp libxcb
```

# Build

## Clone the repository
```
git clone https://github.com/SaschaWillems/Vulkan
cd Vulkan
```

## Build everything
```
mkdir -p build
cd build
cmake ..
make
```

## Run
```
./bin/triangle
```
Due to most of the example programs will try to load the asset with path `./../data/...` (provided the current directory you're executing this command is `Vulkan/build` right after you successfully built with cmake in previous step).

If you see the similar output as following

```
The file may be part of the additional asset pack.

Run "download_assets.py" in the repository root to download the latest version.
```

This means such example program lacks of required assets to work with it. Follow such instruction to download asset before running it again.

# Troubleshooting

## Enable DRI3
```
cat << EOF > /etc/X11/xorg.conf.d/20-intel.conf
Section "Device"
   Identifier  "Intel Graphics"
   Driver      "intel"
   Option      "DRI"    "3"
EndSection
EOF
```