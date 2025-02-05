# Bootloader Theming (GRUB) : 

### Installation Process 


> GRUB Theme Directory 


* Themes installed are usually placed in : 

``` 
/boot/grub/themes/
```

or

```
 /usr/share/grub/themes/ 
```


* Change or add this line in your ``` /etc/default/grub ``` 


```
 GRUB_THEME="/boot/grub/themes/my-theme/theme-name.txt
```

* Then, update GRUB

```
 sudo grub-mkconfig -o /boot/grub/grub.cfg 
```


### List of Themes that I liked

* [Xenlism](https://github.com/xenlism/Grub-themes)
* [Sekiro](https://github.com/semimqmo/sekiro_grub_theme)
* [Elegant](https://github.com/vinceliuice/Elegant-grub2-themes)
* [Wuthering Waves](https://github.com/vinceliuice/Wuthering-grub2-themes)
* [Anime](https://github.com/MrVivekRajan/Grub-Themes)


# Login Manager (SDDM)


## List of sddm themes

* [Astronaut](https://github.com/Keyitdev/sddm-astronaut-theme)



