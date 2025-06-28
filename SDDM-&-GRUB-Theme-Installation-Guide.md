# SDDM (Display Manager) : 

* If sddm not installed in your arch, Install & enable it -
```
sudo pacman -S sddm
````
```
sudo systemctl enable sddm
```

* There is general guide to install any of sddm theme, what you need to do is **Copy your whatever theme** to this location -
``
/usr/share/sddm/themes
``
* Create a file ``theme.conf`` to this location ``/etc/sddm.conf.d``, If dir not exits then create it by running - 
```
sudo mkdir -p /etc/sddm.conf.d
```
```
sudo nano /etc/sddm.conf.d/theme.conf
```
* And following contents to **theme.conf**
```
[Theme]
Current=your-theme-name
```
* That's all...

### Mine sddm theme setup :

* Clone the repo -
```
https://github.com/aczw/sddm-theme-corners.git
```
* Packages required to work this theme -
```
pacman -S --needed qt5-graphicaleffects qt5-svg qt5-quickcontrols2
```
* Followed by cd/sddm-theme-corners/ and ``corners`` copy this theme to ... rest follow the guide above  



&nbsp;

# GRUB (Boot Manager) : 

* Download your whatever themes
* Check Is ``/boot/grub/themes`` dir present? If not then create it -
```
sudo mkdir -p /boot/grub/themes
```
* Now, Copy your theme to it -
```
sudo cp -r path-to-theme-folder /boot/grub/themes/
```
* Edit grub config file to use this theme -
```
sudo nano /etc/default/grub
```
* Add this line, Give full path of your ``theme.txt`` file
```
GRUB_THEME="/boot/grub/themes/your-theme-name/theme.txt"
```
* Now, It's time to update grub configuration, just run -
```
sudo grub-mkconfig -o /boot/grub/grub.cfg
```