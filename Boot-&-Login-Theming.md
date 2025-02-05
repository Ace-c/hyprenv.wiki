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




* After placing the theme in the appropriate directory, set it in /etc/default/grub:

```
 GRUB_THEME="/boot/grub/themes/my-theme/theme.txt
```

* Then, update GRUB:

```
 sudo grub-mkconfig -o /boot/grub/grub.cfg 
```


* Checkout other themes too, Here is my few recommendation

  https://github.com/xenlism/Grub-themes
https://github.com/semimqmo/sekiro_grub_theme






