## Mac
```bash
wails build -platform "darwin/universal"
create-dmg 'build/bin/qdl.app' --overwrite ./build/bin
mv -f "build/bin/qdl $(jq -r '.info.productVersion' wails.json).dmg" "build/bin/qdl_$(jq -r '.info.productVersion' wails.json)_mac.dmg"
```

## Windows
```bash
wails build -f -nsis -platform "windows/amd64" -webview2 Embed -skipbindings && mv -f "build/bin/qdl-amd64-installer.exe" "build/bin/qdl_$(jq -r '.info.productVersion' wails.json)_win_amd64.exe"
wails build -f -nsis -platform "windows/arm64" -webview2 Embed -skipbindings && mv -f "build/bin/qdl-arm64-installer.exe" "build/bin/qdl_$(jq -r '.info.productVersion' wails.json)_win_arm64.exe"
```

## Linux

###  docker方式
> x86_64
```bash
docker build --network host -f build/linux/dockerfile -t qdl-amd-linux .
docker run -it --name qdl-amd-build --network host --privileged -v ./:/www/qdl qdl-amd-linux /bin/bash
# 容器内
cd /www/qdl
wails build -platform "linux/amd64" -s -skipbindings

# 打包debian
cp build/bin/qdl build/linux/Debian/usr/local/bin/
echo "$(cat build/linux/Debian/DEBIAN/.control | sed -e "s/{{Version}}/$(jq -r '.info.productVersion' wails.json)/g" -e "s/{{Architecture}}/amd64/g")" > build/linux/Debian/DEBIAN/control
dpkg-deb --build ./build/linux/Debian build/bin/qdl_$(jq -r '.info.productVersion' wails.json)_linux_amd64.deb

# 打包AppImage
cp build/bin/qdl build/linux/AppImage/usr/bin/

# 复制WebKit相关文件
pushd build/linux/AppImage

for f in WebKitNetworkProcess WebKitWebProcess libwebkit2gtkinjectedbundle.so; do
    path=$(find /usr/lib* -name "$f" 2>/dev/null | head -n 1)
    if [ -n "$path" ]; then
        mkdir -p ./$(dirname "$path")
        cp --parents "$path" .
    else
        echo "⚠️ $f not found, you may need to install libwebkit2gtk"
    fi
done

popd

# 下载appimagetool
wget -O ./build/bin/appimagetool-x86_64.AppImage https://github.com/AppImage/AppImageKit/releases/download/13/appimagetool-x86_64.AppImage 
chmod +x ./build/bin/appimagetool-x86_64.AppImage
./build/bin/appimagetool-x86_64.AppImage build/linux/AppImage build/bin/qdl_$(jq -r '.info.productVersion' wails.json)_linux_amd64.AppImage

mv -f build/bin/qdl build/bin/qdl_$(jq -r '.info.productVersion' wails.json)_linux_amd64
```

> arm64
```bash
# arm
docker build --platform linux/arm64 --network host -f build/linux/dockerfile -t qdl-arm-linux .
docker run --platform linux/arm64 -it --name qdl-arm-build --network host --privileged -v ./:/www/qdl qdl-arm-linux /bin/bash
# 容器内
cd /www/qdl
wails build -platform "linux/arm64" -s -skipbindings

# 打包debian
cp build/bin/qdl build/linux/Debian/usr/local/bin/
echo "$(cat build/linux/Debian/DEBIAN/.control | sed -e "s/{{Version}}/$(jq -r '.info.productVersion' wails.json)/g" -e "s/{{Architecture}}/arm64/g")" > build/linux/Debian/DEBIAN/control
dpkg-deb --build ./build/linux/Debian build/bin/qdl_$(jq -r '.info.productVersion' wails.json)_linux_arm64.deb

mv -f build/bin/qdl build/bin/qdl_$(jq -r '.info.productVersion' wails.json)_linux_arm64
```

### Arch Linux 

[![Packaging status](https://repology.org/badge/vertical-allrepos/qdl.svg)](https://repology.org/project/qdl/versions)

```bash
yay -Syu qdl 
```
### Linux 本地编译

```bash
git clone https://github.com/lzt3037-ai/qdl.git
cd qdl
# -- GO Proxy --
# 如果国内编译时 go 下载慢或报错，可以设置 go 国内代理加速，否则不用设置
export GO111MODULE=on
export GOPROXY=https://goproxy.cn,direct
# -- Go Proxy --
wails build
cd build
sudo install -Dvm755 bin/qdl -t /usr/bin
sudo install -Dvm644 appicon.png /usr/share/icons/hicolor/512x512/apps/qdl.png
sudo install -Dvm644 build/linux/Arch/qdl.desktop /usr/share/applications/qdl.desktop 
```
