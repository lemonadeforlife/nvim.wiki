# C/C++ Guides for Linux/WSL (Ubuntu):
```bash
sudo apt update
sudo apt install build-essential
```
Also to avoid getting standard library errors from clangd you got to install latest gcc & g++ library. For that use:
```bash
apt search gcc | grep -o 'gcc-[0-9]\+' | sort -Vr | uniq
```
You will get latest gcc compiler version first row. install that version.  

Example:  
let's say it's gcc-12. Then install that:
```
sudo apt install gcc-12
```

# C/C++ Guides for Fedora
```bash
sudo dnf update
sudo dnf install gcc gcc-c++ make
sudo dnf install clang clang-tools-extra
```

# C/C++ Guides for Windows (Native Support)
Head Over to [MSYS2](https://www.msys2.org) & download the installer. 

It will launch **MSYS2 UCRT64**. Now Run the following command:
```bash
pacman -S mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-clang-tools-extra
```
Now add `DRIVE:\path\to\ucrt64\bin` path to your environment Path on User Variable

Example:  
If that you have installed msys2 to default location (C:\msys2).
Then add `C:\msys64\ucrt64\bin` it to environment path variable.