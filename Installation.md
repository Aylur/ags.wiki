# From source

## Dependencies
* nodejs or typescript
* gjs
* gtk3
* gtk-layer-shell

## Optional
* socat (Hyprland)
* gnome-bluetooth-3.0 (Bluetooth)
* upower (Battery)
* networkmanager (Network)

## Install

```bash
# Arch
yay -S nodejs gjs gtk3 gtk-layer-shell socat gnome-bluetooth-3.0 upower networkmanager
```

```bash
# Fedora
sudo dnf install nodejs gjs gtk3 gtk-layer-shell socat gnome-bluetooth upower NetworkManager
```

```bash
# clone
git clone --recursive https://github.com/Aylur/ags.git
cd ags
npm install # this install typescript locally

# build and install
meson setup build
meson install -C build
```

# Running
```bash
ags
```