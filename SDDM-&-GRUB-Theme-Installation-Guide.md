# SDDM (Display Manager) : 

* If sddm not installed in your arch, Installed it by running -
```
sudo pacman -S sddm
````
* There is general guide to install any of sddm theme, what you need to do is **Copy your whatever theme** to this location -
```
/usr/share/sddm/themes
```
* And, create a .conf file in /etc/sddm.conf.d/ with the following contents - 
```
[Theme]
Current=your-theme-name
```
* That's all you need to do



&nbsp;

# GRUB (Boot Manager) : 



