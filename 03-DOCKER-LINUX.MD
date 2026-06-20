# ANEXO: Guía de Instalación de Docker en Debian (Repositorio Oficial)

Este apartado registra los pasos exactos que se ejecutaron para instalar Docker Engine y el plugin de Docker Compose utilizando los repositorios oficiales de Docker, garantizando la versión más estable y actualizada.

## 1. Preparación del Sistema

Antes de añadir el repositorio, se actualizaron los índices de paquetes y se instalaron las herramientas necesarias para manejar transferencias seguras por HTTPS:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
```

## 2. Configuración de Llaves y Repositorio de Docker

Para asegurar que Debian confíe en los paquetes descargados de Docker, se importó su clave criptográfica GPG y se registró el canal 'stable':

**Crear directorio para la llave:**
```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

**Descargar e importar la clave GPG:**
```bash
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

**Agregar el repositorio oficial a las fuentes de APT:**
```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

## 3. Instalación de Componentes de Docker

Con el repositorio enlazado, se actualizaron las fuentes de software y se instaló el motor de Docker junto con el comando nativo de 'compose':

```bash
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## 4. Gestión del Servicio en Debian

Docker queda configurado como un servicio del sistema administrado por systemd. Se inicia automáticamente tras cada reinicio del servidor.

**Comandos de control del daemon de Docker:**

| Acción | Comando |
|--------|---------|
| Verificar si está corriendo | `sudo systemctl status docker` |
| Iniciar el servicio | `sudo systemctl start docker` |
| Detener el servicio | `sudo systemctl stop docker` |
| Habilitar inicio automático | `sudo systemctl enable docker` |

## 5. Verificación de Versiones Instaladas

Para comprobar que tanto el motor como el orquestador quedaron bien vinculados en la consola, se utilizan los comandos de versión:

```bash
docker --version
docker compose version
```


# Entra a tu carpeta
cd containers/mongodb

# Levanta el contenedor en segundo plano (detached mode)
sudo docker compose up -d