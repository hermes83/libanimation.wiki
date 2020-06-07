## Manual

In order to build the source code, you need Meson and Ninja build tools.

1. Create a working directory

```bash
mkdir libanimation-patched && cd libanimation-patched
```

2. Install dependencies

3. clone this repo 

```bash
git clone https://github.com/hermes83/libanimation.git
```

4. Build packages from sources

```bash
cd libanimation
meson . build
ninja -C build
```

5. Install

```bash
sudo ninja -C build install
```