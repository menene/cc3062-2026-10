# Dominio + Cloudflare


## 1. Compra de un dominio

Un dominio es un nombre legible por humanos que se traduce a una dirección IP mediante el sistema DNS (Domain Name System).

Ejemplo:

* Dominio: `midominio.com`
* IP: `34.xxx.xxx.xxx`

El dominio no aloja contenido por sí mismo; solo apunta a servicios.


### 1.2 Registrar

Un dominio se compra a través de un registrador. Algunos ejemplos:

* Namecheap
* Google Domains
* GoDaddy
* Porkbun

Requisitos mínimos:

* Acceso al panel DNS o a los nameservers
* Posibilidad de modificar registros NS


## 2. Cloudflare

Cloudflare actúa como:

* Proveedor DNS
* CDN
* Firewall
* Proxy inverso *

Ventajas principales:

* DNS rápido y distribuido
* Panel de control claro
* Plan gratuito suficiente para prácticas
* Fácil integración con proveedores cloud (GCP, AWS, etc.)


## 3. Crear cuenta y zona DNS en Cloudflare

### 3.1 Crear cuenta

1. Ingresar a [https://www.cloudflare.com](https://www.cloudflare.com)
2. Crear una cuenta gratuita
3. Verificar correo electrónico


### 3.2 Agregar un dominio

1. En el panel de Cloudflare seleccionar Add a site
2. Ingresar el dominio comprado (ej: `midominio.com`)
3. Seleccionar el plan Free

Cloudflare escaneará los registros DNS existentes (si los hay).


## 4. Delegar DNS a Cloudflare

Delegar DNS implica indicar que:

> Cloudflare será la autoridad DNS del dominio

Esto se hace modificando los nameservers (NS) en el registrar.


### 4.1 Nameservers de Cloudflare

Cloudflare asigna normalmente 2 nameservers, por ejemplo:

* `alice.ns.cloudflare.com`
* `bob.ns.cloudflare.com`

Estos valores son únicos por dominio.


### 4.2 Cambiar nameservers en el registrador

En el panel del registrador:

1. Buscar configuración DNS / Nameservers
2. Reemplazar los nameservers actuales
3. Colocar exclusivamente los nameservers de Cloudflare
4. Guardar cambios

> No mezclar nameservers de distintos proveedores.


## 5. Propagación DNS

Una vez cambiados los NS:

* La propagación puede tardar entre 5 minutos y 24 horas
* Durante este tiempo el dominio puede comportarse de forma intermitente


## 6. Gestión DNS desde Cloudflare

Cuando el dominio esté activo:

* Cloudflare pasa a ser el único lugar donde se gestionan los registros DNS

Ejemplos de registros:

* `A` → dominio a IP
* `CNAME` → alias
* `MX` → correo

> El panel DNS del registrador ya no se usa.


## 7. Errores comunes

* Crear registros DNS antes de delegar NS
* Mezclar nameservers de distintos proveedores
* Esperar que el dominio funcione inmediatamente
* Configurar DNS en el registrador luego de usar Cloudflare
