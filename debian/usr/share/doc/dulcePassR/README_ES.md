# dulcePassR

**dulcePassR** es una herramienta ligera para recuperar contraseñas de usuario cuando se ha perdido el acceso al sistema.
Está diseñada para sistemas basados en Debian/Ubuntu (MX Linux, Mint, Debian, Ubuntu).

## Características

- Restablece la contraseña de cualquier usuario local.
- Funciona completamente sin conexión.
- Interfaz sencilla y guiada en modo texto.
- Se instala fácilmente mediante paquete .deb.
- Puede ejecutarse directamente desde GRUB usando **init=/usr/local/sbin/dulcePassR**

## Instalación

Si está empaquetado como .deb, instálalo con:
```bash
sudo apt install ./dulcepassr.deb
```

O directamente con dpkg:
```bash
sudo dpkg -i dulcepassr.deb
```

## Cómo usarlo (desde GRUB)

1. Reinicia tu sistema y accede al menú de GRUB.

2. Selecciona tu entrada de Linux y presiona e para editar.

3. Busca la línea que comienza con:
```bash
linux /boot/vmlinuz...
```
Al final de esa línea, elimina *quiet splash* y añade:
```bash
init=/usr/local/sbin/dulcePassR
```
5. Pulsa Ctrl + X o F10 para iniciar.

6. dulcePassR se ejecutará automáticamente.

7. Selecciona el usuario e introduce la nueva contraseña.

8. Reinicia normalmente.

## Advertencia de seguridad

Cualquier persona con acceso físico a tu equipo y acceso al menú de GRUB puede restablecer tu contraseña, con o sin esta herramienta.

Para proteger tu dispositivo, utiliza:
- Contraseña en BIOS/UEFI
- Contraseña en GRUB
- Cifrado completo del disco

## Licencia

Licencia MIT - libre para uso y modificación con fines personales o profesionales.
