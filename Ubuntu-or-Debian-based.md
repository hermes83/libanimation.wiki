## Ubuntu or Debian based

1. Create a working directory

```bash
mkdir libanimation-patched && cd libanimation-patched
```

2. Install dependencies

```bash
sudo apt install git build-essential fakeroot dpkg dpkg-dev debhelper cdbs \
gobject-introspection googletest google-mock libgirepository1.0-dev \
libglib2.0-dev libgtest-dev meson
```

3. Download sources

```bash
git clone https://github.com/hermes83/libanimation.git
```

4. Build packages from sources

```bash
cd libanimation && dpkg-buildpackage -rfakeroot -b -uc -us
```

5. Install builded packages

```bash
sudo dpkg --install ../libanimation0_0.0.0_amd64.deb \
../libanimation-glib0_0.0.0_amd64.deb \
../gir1.2-animation-glib-0_0.0.0_amd64.deb
```