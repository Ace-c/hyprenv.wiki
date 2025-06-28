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
* After then create a file ``theme.conf`` in this location /etc/sddm.conf.d, If dir not exits then create it by running - 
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
* That's all you need to do



&nbsp;

# GRUB (Boot Manager) : 



