1. Create a working directory

```bash
mkdir libanimation-patched && cd libanimation-patched
```

2. Download RPM spec file

```bash
wget https://raw.githubusercontent.com/hermes83/libanimation/master/fedora/libanimation.spec
```

3. Install dependecies

```bash
sudo yum install git meson rpm-build gmock gtest gmock-devel gtest-devel \ 
gobject-introspection gobject-introspection-devel gcc-c++ glib2-devel \
gobject-introspection-devel rpmdevtools
```

4. Build package from sources

```bash
rpmbuild -bb libanimation.spec
```

5. Install builded packages

```bash
sudo yum install /root/rpmbuild/RPMS/x86_64/libanimation-devel-3.8.1-1.fc32.x86_64.rpm \
/root/rpmbuild/RPMS/x86_64/libanimation-3.8.1-1.fc32.x86_64.rpm
```