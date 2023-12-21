# Configuracion de entorno en Arch linux con bspwm y sxhkd

### Recursos utilizados
- zsh
- alacritty
- bspwm
- sxhkd
- colorls
- feh
- WMNAME

### VirtualBox

Existe una libreria para virtual box

`sudo pacman -Sy virtualbox-guest-utils`

`sudo systemctl enable vboxservice.service`

Para terminar de habilitar los paquetes de VirtualBox

`sudo mount /dev/cdrom /mnt` Si no funciona podemos probar con  `sudo mount /dev/sr0 /mnt`

Una vez montada la unidad, hacemos una copia de todos los archivos en otro directorio y le concdemos permisos a `autorun.sh`  y  `VBoxLinuxAdditions.run`


`chmod 777 VBoxLinuxAdditions.run` 

`sudo ./VBoxLinuxAdditions.run`

### Configuración

Para ver las zonas horarias disponibles:

`timedatectl list-timezones`

Para establecer la zona horaria:

`timedatectl set-timezone Zone/SubZone`

https://wiki.archlinux.org/title/System_time



### BSPWM y SXHKD

Suele haber un ejemplo de configuracion en ``/usr/share/doc/bspwm/examples``

Copiamos ``bspwmrc`` y ``sxhkdrc `` en ``./config/bspwm`` y ``./config/sxhkd``
Si la carpeta ``./config`` no existe, entonces la creamos



Es importante que el archivo de configuracion de bspwm tenga permisos.
```
chmod +x ~/.config/bspwm/bspwmrc
```





### ZSH

`sudo pacman -S zsh zsh-completions zsh-autosuggestions`

https://github.com/zsh-users/zsh-autosuggestions/tree/master


### Fuentes 
Descargar las fuentes de  https://www.nerdfonts.com/
Extraer en `~/.local/share/fonts/nerd-fonts`