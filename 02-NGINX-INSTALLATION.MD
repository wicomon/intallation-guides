# Guía de Instalación: Nginx con SSL en Debian

Guía paso a paso para instalar Nginx, configurar un proxy inverso hacia una aplicación local y configurar certificados SSL con Certbot.

## Paso 1: Instalar Nginx

```bash
sudo apt install nginx
```

## Paso 2: Configurar Nginx como Proxy Inverso

Editamos el archivo de configuración por defecto:

```bash
sudo nano /etc/nginx/sites-available/default
```

Dentro del bloque `server`, agregamos o modificamos la configuración para redirigir el tráfico a nuestra aplicación:

```nginx
server_name yourdomain.com www.yourdomain.com;

location / {
    proxy_pass http://localhost:8000; # your app's port
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
}
```

## Paso 3: Reiniciar Nginx

```bash
sudo service nginx restart
```

## Paso 4: Instalar Certbot para SSL

Agregamos el repositorio de Certbot e instalamos el plugin de Nginx:

```bash
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
sudo apt-get install python3-certbot-nginx
```

## Paso 5: Obtener Certificado SSL

Ejecutamos Certbot para obtener e instalar automáticamente el certificado SSL:

```bash
sudo certbot --nginx -d julcani.wapsi.io -d julcani-back.wapsi.io
```

Certbot configurará automáticamente Nginx para usar el certificado SSL y redirigirá el tráfico HTTP a HTTPS.
