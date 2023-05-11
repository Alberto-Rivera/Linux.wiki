<p align = "center"> 
<image src="https://avatars.githubusercontent.com/u/4673648?s=280&v=4" alt="Descripción de la imagen">
</p>

# Instalación 

##### Distribución de teclado

```bash
loadkeys la-latin1
```

##### Identificar discos y particiones

```bash
lsblk
```

##### Crear particiones

```bash
cfdisk /dev/sdX

   800 mb boot/efi  (EFI system)
   400 mb boot      (ext3)
    -- gb swap      (swap linux)
   --- gb raíz      (ext4) 
```

| Partición     | Formato     |
|:---: |:---: |
| EFI | `mkfs.vfat -F32 / dev/sdX1`|
|Boot| `mkfs.ext3 /dev/sdX2` |
| Swap | `mkswap /dev/sdX3` |
| Raíz | `mkfs.ext4 /dev/sdX4` |

##### Montar particiones

|Partición|Directorio| Montaje|
|:----:|:-----:| :----:|
| Raíz | | `mount /dev/sdX4 /mnt` |
| Swap | | `swapon /dev/sdX3` |
| Boot | `mkdir /mnt/boot` | `mount /dev/sdX2 /mnt/boot` |
| EFI  | `mkdir /mnt/boot/efi` | `mount /dev/sdX1 /mnt/boot/efi` |

##### Sistema base

```bash
pacstrap /mnt base base-devel linux linux-firmware linux-headers dkms sudo nvim
```

##### Fstab

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

##### Cargar instalación

```bash
arch=chroot /mnt
``` 

##### Zona horaria

```bash
timedatectl list-timezones | grep Mexico
``` 

```bash
ln -sf /usr/share/zoneinfo/America/Mexico_City /etc/localtime
```

##### Sincronizar reloj del sistema y hardware

```bash
hwclock --systohc
```

##### Codificación de caracteres e idioma
 
```
nvim /etc/locale.gen
LANG=es_MX.UTF-8
```  
```bash
locale-gen
```
```bash
echo LANG=es_MX.UTF-8 >> /etc/locale.conf
```

##### Teclado 

```bash
echo KEYMAP=la-latin1 >> /etc/vconsole.conf
```

##### Red

```bash
echo "hostname" >> /etc/hostname
```
```bash
nvim /etc/hosts
  
    127.0.0.1  localhost
    ::1        localhost
    127.0.1.1  localhost
```
##### Contraseña root

```bash
passwd
```

##### Instalar paquetes adicionales

```bash
pacman -S grub efibootmgr networkmanager mtools wget dosfstools net-tools cups cups-pdf openssh git ntfs-3g neofetch usbutils exa bat bluez bluez-utils unzip unrar zip p7zip mlocate playerctl mtpfs  libmtp fzf zsh mesa mesa-demos s-nail xclip udiskie xdg-user-dirs kitty pass
```

###### Instalación dual (windows/linux) agregar: os-prober

##### GRUB

```bash
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB grub-mkconfig -o /boot/grub/grub.cfg
```

##### Ajustar imagen de arranque

```bash
nvim /etc/mkinitcpio.conf
  
  MODULES=(ext4)  
  HOOKS=(base udev resume autodetect modconf block filesystems keyboard fsck) 
```
```bash
mkinitcpio -p linux
```

##### Habilitar servicios

```bash
systemctl enable NetworkManager  
systemctl enable sshd  
systemctl enable cups.service
```
##### Crear usuario
 
```bash
useradd -mg wheel "nombre de usuario"  
passwd "usuario creado"
```
```bash
EDITOR=nvim visudo
%wheel ALL=(ALL:ALL) ALL
```
##### Crear directorios de usuario
 
```bash
xdg-user-dirs-update
```
##### Terminar instalación
 
```bash
exit  
umount -R /mnt  
swapoff -a  
reboot
```

#### X.org

```bash
sudo pacman -S xorg xorg-server xorg-apps xorg-xclock xorg-twm xterm xorg-xinit xorg-setxkbmap
```

#### Driver de vídeo

```bash
lspci | grep VGA
pacman -Ss xf86-video
```

#### Codecs de audio y vídeo

```bash
sudo pacman -S --noconfirm gstreamer gst-plugins-bad gst-plugins-base gst-plugins-base-libs gst-plugins-good gst-plugins-ugly xine-lib libdvdcss libdvdread dvd+rw-tools vlc lame
```

#### Mkinitcpio firmware

```bash
git clone https://aur.archlinux.org/mkinitcpio-firmware.git
```

#### Black arch

```bash
curl -O https://blackarch.org/strap.sh 
sudo chmod +x  ./strap.sh
sudo ./strap.sh
```
#### Paru

```bash
git clone https://aur.archlinux.org/paru-bin.git
```

#### Yay

```bash
git clone https://aur.archlinux.org/yay.git
```

#### Paquetes yay
 
```bash
readahead  
nunmlockx  
7-zip
```

#### Gestor de sesiones SDDM

```bash
sudo pacman -S sddm sddm-kcm
sudo systemctl enable sddm.service
```
#### SDDM sólo en monitor principal

```bash
xrandr
sudo nvim /usr/share/sddm/scripts/Xsetup
xrandr --output HDMI-A-0 --off
```
#### AwesomeWM

```bash
git clone https://aur.archlinux.org/awesome-git.git  
sudo chmod 777 awesome-git
cd awesome-git  
makepkg -fsri
```
```bash
sudo pacman -S lxappearance vicious picom  
sudo mkdir .config/awesome
sudo cp /etc/xdg/awesome/rc.lua ~/.config/awesome
```

```bash
sudo nvim /usr/share/xsessions/awesomewm.desktop
    
    [Desktop Entry]
    Name=awesome
    Comment=Highly configurable framework window manager
    TryExec=awesome
    Exec=awesome
    Type=Application
    Icon=/usr/share/pixmaps/awesome.xpm
    Keywords=Window manager 
```
```bash
reboot
```
