The easy way to compile from source is to use tool such as pacaur from the [AUR repo](https://aur.archlinux.org/packages/libanimation-gnome-shell-git):

```bash
pacaur -S libanimation-gnome-shell-git
```

Alternatively you can follow the instructions:

1. Create a working directory

```bash
mkdir libanimation-patched && cd libanimation-patched
```

2. Download PKGBUILD file

```bash
wget https://aur.archlinux.org/cgit/aur.git/snapshot/libanimation-gnome-shell-git.tar.gz
tar -zxvf libanimation-gnome-shell-git.tar.gz
cd libanimation-gnome-shell-git
```

3. Build package from sources

```bash
makepkg
```

4. Install builded packages

```bash
sudo pacman -U libanimation-gnome-shell-*.pkg.tar.xz
```