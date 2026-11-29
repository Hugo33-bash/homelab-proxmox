## AppAmor: cunado Samba no deja acceder aunque todo esté bien

## El síntoma
Los permisos de la carpeta (`chmod`/ `chown`) y el `smb.conf` son correctos pero el cliente recibe "acceso denegado" o no ve los archivos.

## Por qué pasa
AppArmor limita a qué archivos puede acceder cada programa. Si el perfil de `smbd` no incluye tu carpeta compartida, lo bloquea aunque linux diga que tienes permisos.

## 1. Comprobar si AppAmor está activo para samba
```bash
sudo aa-status | grep -i smb
```

### 2. Confirmar que es la causa (mirar los DENIED)
```bash
sudo journalctl -k | grep -i 'apparmor.*DENIED'
```
Si ves algo como esto, es AppArmor
```
apparmor="DENIED" operation="open" profile="smbd" name="/srv/compartido/..." requested_mask="r" denied_mask="r"
```
El campo `name=` te dice la ruta de bloquea

## 3. Solución: permitir la ruta en el perfil local
Se edita el archivo `local` (no el perfil principal) para que una actualizacion del paquete no borre el cambio:
```bash
sudo nano /etc/apparmor.d/local/usr.sbin.smbd
```
Añade (cambia la ruta por la tuya)
```
/srv/compartido/ r,
/srv/compartido/** rwk,
```
- `r` leer, `w` escribir, `k` bloquear archivos (Samba lo necesita).
- `**` incluye todo lo que hay dentro, subcarpetas incluidas.
Recarga el perfil y reinicia Samba:
```bash
sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.smbd
sudo systemctl restart smbd
```

### 4. Prueba rápida (solo para diagnosticar)
```bash
sudo aa-complain /usr/sbin/smbd   # no bloquea, solo registra
sudo aa-enforce /usr/sbin/smbd    # volver al modo normal
```
Si con `complain` funciona, está confirmado que era AppArmor.
**No lo dejes desactivado**: la solución correcta es el paso 3.
