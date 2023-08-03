# From source

## Optional dependencies
* socat (Hyprland)
* gnome-bluetooth-3.0 (Bluetooth)
* upower (Battery)
* networkmanager (Network)

## Install

```bash
# Arch
sudo pacman -S typescript npm meson gjs gtk3 gtk-layer-shell socat gnome-bluetooth-3.0 upower networkmanager gobject-introspection
```

```bash
# Fedora
sudo dnf install typescript npm meson gjs-devel gtk3-devel gtk-layer-shell socat gnome-bluetooth upower NetworkManager pulseaudio-libs-devel
```

```bash
# Ubuntu
sudo apt install node-typescript npm meson libgjs-dev gjs libgtk-layer-shell-dev libgtk-3-dev libpulse-dev socat network-manager-dev libgnome-bluetooth-3.0-dev
```

```bash
# Nix
nix profile install github:Aylur/ags

# or try it without installing
nix run github:Aylur/ags
```

```bash
# clone
git clone --recursive https://github.com/Aylur/ags.git
cd ags
npm install

# build and install
meson setup build
meson install -C build
```

# Running
```bash
ags
```