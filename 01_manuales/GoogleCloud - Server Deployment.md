# Guía práctica: Servidor Linux en Google Cloud Platform (GCP)

## 1. Google Cloud Platform (GCP)

Google Cloud Platform (GCP) es la plataforma de computación en la nube de Google. Provee servicios de infraestructura (IaaS), plataforma (PaaS) y software (SaaS).

Componentes relevantes:

* Compute Engine: máquinas virtuales
* Firewall a nivel de red (VPC)
* Metadata por proyecto e instancia
* OS Login para control centralizado de accesos SSH


## 2. Creación del servidor

1. Ingresar a Google Cloud Console
2. Compute Engine → VM instances → Crear instancia

Configuración sugerida:

* Nombre: `significativo`
* Región / Zona: cualquiera
* Tipo de máquina: depende
* Sistema Operativo: **Ubuntu 22.04 LTS**
* Firewall:
  * ☑ Permitir tráfico HTTP
  * ☑ Permitir tráfico HTTPS

Crear la instancia.

## 3. Actualizar

Siempre se lo saltan pero es muy importante...

```
sudo apt update
sudo apt upgrade
```

### 3.1 Vim

No es necesario que usen vim, pueden fácilmente usar nano. Esto es una elección personal.

```
apt install vim
apt install nano
```

## 4. Configuración inicial

Desde la lista de VMs:

* Click en SSH (Web SSH)

Esto abre una terminal web y permite acceso inicial.

## 5. Cambios al SSH

### 5.1 Deshabilitar OS Login

OS Login bloquea la autenticación por contraseña y el acceso root tradicional. Busca obligarnos a usar formas más seguras de conectarnos.

> El acceso por `root` mediante contraseña **no es recomendado en producción**.


Pasos:

1. Compute Engine → VM → Edit
2. Metadata
3. Agregar:

   ```
   enable-oslogin = FALSE
   ```
4. Guardar cambios



### 5.2 Configurar servicio SSH

Editar el archivo principal:

```
sudo vi /etc/ssh/sshd_config
```

Asegurar que existan estas líneas:

```
PermitRootLogin yes
PasswordAuthentication yes
UsePAM yes
```


### 5.3 Modificar archivos `cloudimg`

> Esto solo aplica para GCP

En Ubuntu sobre GCP, estos archivos sobrescriben `sshd_config`.

Listar:

```
ls /etc/ssh/sshd_config.d/
```

Editar ambos archivos:

```
sudo vi /etc/ssh/sshd_config.d/50-cloudimg-settings.conf
sudo vi /etc/ssh/sshd_config.d/60-cloudimg-settings.conf
```

Lo que encontremos en no de estas opciones las pasamos a yes:

```
PermitRootLogin yes
PasswordAuthentication yes
```

### 5.4 Reiniciar SSH correctamente

```
sudo systemctl restart ssh
sudo systemctl restart ssh.socket
```

Podemos revisar el estado del socket corriendo:
```
sudo systemctl status ssh.socket
```

Verificar configuración efectiva:

```
sudo sshd -T | grep -E "passwordauthentication|permitrootlogin"
```

Salida esperada:

```
passwordauthentication yes
permitrootlogin yes
```


## 6. Definir contraseña al usuario root

Por defecto el usuario root no tiene password definida ya que la configuración predeterminada es que no se permita ingresar con contraseña y menos con el usuario root.

```
sudo passwd root
```

Verificar estado:

```
sudo passwd -S root
```

Debe indicar `P` (password set).


## 7. Conectarse por SSH externo

Desde la máquina local:

```
ssh root@IP_PUBLICA
```

## 8. Instalar Nginx

Nginx será nuestro Web Server se va a encargar de capturar el tráfico http y https y nos va a permitir decidir cómo rutear el mismo.

```
sudo apt install nginx -y
```


## 9. Levantar Nginx como servicio

Dado que el objetivo de nuestro Web Server es escuchar siempre que el servidor esté corriendo, queremos que el servicio corra siempre y no solo cuando la consola está abierta.

```
sudo systemctl start nginx
sudo systemctl enable nginx
```

Verificar estado:

```
sudo systemctl status nginx
```

Acceder desde el navegador:

```
http://IP_PUBLICA
```

## 9. Mostrar Directorios

> Esta es otra cosa que NO es recomendada, es solo para aprender pero NO se debe hacer en producción

En este caso el `autoindex` se habilita **a nivel de Nginx**, no desde virtual hosts.

Editar el archivo principal de configuración:

```
sudo vi /etc/nginx/nginx.conf
```

Dentro del bloque `http {}` agregar o asegurar:

```
autoindex on;
```

Ejemplo:

```
http {
    ...
    autoindex on;
    ...
}
```

Guardar los cambios y reiniciar Nginx:

```
sudo systemctl restart nginx
```

## 10. Root del WebServer

El directorio defaul y base de Nginx está ubicado en:

```
/var/www/html
```

Todo lo que esté dentro de esa carpeta sera ruteado desde la url. relativo a este directorio

## IMPORTANTE

* No usar root + contraseña en producción
* Usar claves SSH
* No mostrar directorios

En clase lo hacmos para que entiendan qué pasa pero siempre hay que ser cuidadosos... El Internet es un lugar maravilloso nefasto y peligroso a la vez.