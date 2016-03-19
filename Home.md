Welcome to the Vulkan wiki!

# Ubuntu

This is what I had to do to get this working on Ubuntu 16.04

## Get

Get the Vulkan sources (Intel is what I'm running)
* https://launchpad.net/~canonical-x/+archive/ubuntu/vulkan
<pre>
sudo apt-add-repository ppa:canonical-x/vulkan
sudo apt update
sudo apt install vkcube vulkan-utils mesa-vulkan-drivers
</pre>

These Vulkan demos
<pre>
git clone https://github.com/SaschaWillems/Vulkan
cd Vulkan
</pre>

## Install deps

<pre>
sudo apt install libassimp-dev libxcb1-dev
</pre>

## Build

<pre>
cmake .
make
</pre>

## Run

You need to be in the bin directory (paths are relative to one level above the top directory)
<pre>
cd bin
./triangle
</pre>

## Troubleshooting

Set DRI3
<pre>
cat << EOF > /etc/X11/xorg.conf.d/20-intel.conf
Section "Device"
   Identifier  "Intel Graphics"
   Driver      "intel"
   Option      "DRI"    "3"
EndSection
EOF
</pre>