# xmasfetch 🎄

A zero-dependency Bash fetch script that puts a Santa hat on 16 major Linux distros.

## Supported Distros
`nixos`, `arch`, `cachyos`, `endeavouros`, `manjaro`, `debian`, `ubuntu`, `pop`, `mint`, `fedora`, `nobara`, `opensuse`, `gentoo`, `void`, `alpine`, `kali`

## Install
```bash
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/YOUR_USERNAME/xmasfetch/main/xmasfetch -o ~/.local/bin/xmasfetch
chmod +x ~/.local/bin/xmasfetch
cat << 'EOF' > README.md
# xmasfetch 🎄

A zero-dependency Bash fetch script that puts a Santa hat on 16 major Linux distros.

## Supported Distros
`nixos`, `arch`, `cachyos`, `endeavouros`, `manjaro`, `debian`, `ubuntu`, `pop`, `mint`, `fedora`, `nobara`, `opensuse`, `gentoo`, `void`, `alpine`, `kali`

## Install
```bash
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/YOUR_USERNAME/xmasfetch/main/xmasfetch -o ~/.local/bin/xmasfetch
chmod +x ~/.local/bin/xmasfetch
```

## Usage
```bash
xmasfetch             # auto-detect current distro
xmasfetch -l cachyos  # print only the Christmas logo
xmasfetch nobara      # preview another distro with your stats
xmasfetch --list      # list all supported distros
xmasfetch --all       # preview all logos
```
