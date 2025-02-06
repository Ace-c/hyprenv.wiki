# Hyprland 

Hyprland config file located in ``` $HOME/.config/hypr ```

### How it's configured : 

* There is main file called **hyprland.conf** which manage entire config of hyprland
* To manage the mess in one file, we had separated conf file for : 
  - keybindings.conf
  - theme.conf
  - windowrules.conf

* All these conig files are imported to main conf file hyprland.conf

* We do have lots of theme, to manage themes we created a **themes** folder which contains theme.conf file
* In themes folder we do have common.conf file, which contains common conf like cursor, font etc for each theme
* And there is theme.conf file which contains info of current them conf, symlinked to current theme


```plaintext
/config/
├── hypr/
│   └── hyprland.conf
|   └── keybindings.conf
|   └── windowrules.conf
|   ├──themes/
|      └──theme.conf
|      └──common.conf

