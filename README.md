## 🛠️ Habilitar Wake-on-LAN en Proxmox VE
> [!IMPORTANT]
> Si su servidor está detrás de un proxy corporativo, para descargar el script tiene que exportar las variables para que pueda salir a internet. Si lo usas con autenticación utilice el siguiente formato reajustando los datos de su infraestructura:
http://user:password@proxy.enterprise.cu:3128

#### 👉 **Si lo anterior no es su escenario, vaya directo al punto 1️⃣**

### ✒️ Exportar las variables:
``` sh
export http_proxy="http://proxy.cualquiera.cu:3128/"
export https_proxy="http://proxy.cualquiera.cu:3128/"
```
### ✒️ También tienes que correr los comandos siguientes para que "git" funcione correctamente:

``` sh
echo "[http]" >> ~/.gitconfig
echo "    proxy = http://proxy.cualquiera.cu:3128/" >> ~/.gitconfig
```

### 1️⃣.  Clone el repositorio para descargar el script en su servidor. Copie y pegue en su terminal
``` sh
   git clone https://github.com/ygironb/proxmox_wake-on-lan.git
```
  
### 2️⃣.  Permisos de ejecución:
``` sh
  sudo chmod +x proxmox_wake-on-lan.sh
```
  
### 3️⃣.  Ejecutarlo:  
``` sh
 sudo ./proxmox_wake-on-lan.sh
```


### 💡 *No olvide habilitar la opción en la BIOS*

![HabilitarEnElBIOS](./capturas/01-images.jpg)

![HabilitarEnElBIOS](./capturas/02-images.jpg)

![HabilitarEnElBIOS](./capturas/03-images.jpg)


<p align="center">
  Contántame por Telegram: https://t.me/ygironb81
</p>
