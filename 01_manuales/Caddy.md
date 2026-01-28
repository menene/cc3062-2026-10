# Caddy

## 1. ¿Qué es Caddy?

Caddy es un servidor web moderno, rápido y fácil de configurar.  
Su principal característica es que gestiona automáticamente HTTPS, sin necesidad de configurar certificados manualmente.

Caddy se utiliza para:
- Servir archivos HTML
- Desplegar sitios web
- Exponer aplicaciones web
- Aprender los fundamentos de los servidores web

A diferencia de otros servidores web, Caddy prioriza la simplicidad y la seguridad por defecto.

---

## 2. Página oficial

La documentación y descargas oficiales se encuentran en:

https://caddyserver.com

Desde esta página puedes acceder a:
- Instaladores
- Documentación
- Ejemplos
- Referencia de configuración

---

## 3. Instalación de Caddy

### 3.1 Instalación en Windows

1. Ir a: https://caddyserver.com/download  
2. Seleccionar **Windows** y descargar el archivo `.zip`
3. Extraer `caddy.exe`
4. Copiarlo a una carpeta (por ejemplo `C:\caddy`)
5. Abrir PowerShell o CMD y navegar a la carpeta:

```powershell
cd C:\caddy
```

6. Verificar instalación:

```powershell
caddy version
```

---

### 3.2 Instalación en macOS

Si no tienen instalado Hombrew... deberían.

https://brew.sh/

Con Homebrew:

```bash
brew install caddy
```

Verificar instalación:

```bash
caddy version
```

---

### 3.3 Instalación en Linux (Ubuntu/Debian)

```bash
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo tee /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install caddy
```

Verificar instalación:

```bash
caddy version
```

---

## 4. Configuración

### 4.1 Estructura general del sistema

Todos los proyectos se almacenarán dentro de una carpeta principal llamada `www`.

Ejemplo de estructura:

```
www/
├── Caddyfile
├── pagina1/
│   └── index.html
├── pagina2/
│   └── index.html
├── pagina3/
│   └── index.html
```

Cada subcarpeta representa un proyecto o sitio web distinto.

---

### 4.2 Archivo de configuración (Caddyfile)

El archivo `Caddyfile` debe ubicarse dentro de la carpeta `www` y será único para todos los proyectos.

Contenido del `Caddyfile`:

```caddy
:8080 {
    root * .
    file_server
}
```

---

### 4.3 Explicación de la configuración

- `:8080`  
  Caddy escucha solicitudes HTTP en el puerto 8080.

- `root * .`  
  Define la carpeta actual (`www`) como la raíz del servidor web.

- `file_server`  
  Habilita el servidor de archivos estáticos.

Caddy servirá automáticamente todos los archivos y carpetas que existan dentro de `www`, sin necesidad de configuraciones adicionales.

---

### 4.4 Acceso a los proyectos desde el navegador

Con esta configuración, las rutas funcionan de la siguiente manera:

| URL | Archivo servido |
|----|----------------|
| http://localhost:8080/pagina1 | `pagina1/index.html` |
| http://localhost:8080/pagina2 | `pagina2/index.html` |
| http://localhost:8080/pagina3 | `pagina3/index.html` |

Si una carpeta contiene un archivo `index.html`, Caddy lo servirá automáticamente.

---

## 5. Agregar nuevos proyectos

Para crear un nuevo proyecto:

1. Crear una carpeta dentro de `www`
2. Agregar un archivo `index.html`
3. Acceder desde el navegador usando la ruta correspondiente

Ejemplo:

```
www/
└── pagina4/
    └── index.html
```

Acceso desde el navegador:

```
http://localhost:8080/pagina4
```

No es necesario modificar el `Caddyfile`.

---

## 6. Ejecución permanente de Caddy

### Linux (systemd)

```bash
sudo systemctl enable caddy
sudo systemctl start caddy
```

### macOS (Homebrew)

```bash
brew services start caddy
```

### Windows (laboratorio)

En Windows, Caddy se ejecuta una sola vez desde PowerShell y se mantiene activo mientras la ventana esté abierta.
