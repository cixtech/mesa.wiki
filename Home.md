# Build and Installation Giude
## 1. Install dependencies

pip3 install
```
sudo pip3 install meson==1.4.0 --break-system-packages
sudo pip3 install mako --break-system-packages
sudo pip3 install PyYAML --break-system-packages
```
apt install
```
sudo apt-get install -y meson pkg-config cmake x11proto-dev xtrans-dev libxshmfence-dev mesa-common-dev gcc g++ fontconfig  libgbm-dev libwayland-egl-backend-dev libxcb-glx0-dev libxcb-shm0-dev libx11-xcb-dev libxcb-dri2-0-dev libxcb-dri3-dev libxcb-present-dev libxshmfence-dev libxxf86vm-dev libglvnd-dev byacc flex libxext-dev libxfixes-dev libxrandr-dev
```
## 2. Build and install
```
cd mesa
meson setup build  -Dglvnd=enabled -Dgbm=enabled -Degl=enabled -Dgallium-drivers=zink,softpipe -Dvulkan-drivers=  -Dllvm=disabled  --buildtype=release --prefix=/opt/cixgpu-compat/ --libdir=lib/aarch64-linux-gnu
meson install -C build
ldconfig

```
