1. Create a working directory

```bash
mkdir libanimation-patched && cd libanimation-patched
```

2. Download RPM spec file

```bash
wget https://raw.githubusercontent.com/hermes83/libanimation/master/opensuse/libanimation.spec
```

3. Install dependecies

```bash
sudo zypper install git meson rpm-build gmock gtest gobject-introspection \
gobject-introspection-devel gcc-c++ glib2-devel-static gobject-introspection-devel rpmdevtools
```

4. Build package from sources

```bash
rpmbuild -bb libanimation.spec
```

5. Install builded packages

```bash
sudo zypper install /usr/src/packages/RPMS/x86_64/libanimation-3.8.1-1.x86_64.rpm  \
/usr/src/packages/RPMS/x86_64/libanimation-devel-3.8.1-1.x86_64.rpm
```
