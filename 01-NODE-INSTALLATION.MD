# Guía de Instalación: Node.js 24, npm y PM2 en Debian

Guía paso a paso para limpiar instalaciones previas, configurar el repositorio oficial de NodeSource e instalar Node.js 24 junto con el gestor de procesos PM2 y el módulo de rotación de logs.

## Paso 1: Limpieza de Versiones Previas y Conflictos (Opcional si hay versiones antiguas)

Para evitar conflictos con la versión por defecto de los repositorios de Debian o enlaces rotos anteriores, ejecutamos la limpieza profunda:

```bash
# Eliminar posibles enlaces simbólicos previos de PM2
sudo rm -f /usr/bin/pm2

# Desinstalar por completo versiones anteriores de nodejs y npm
sudo apt-get purge -y nodejs npm
sudo apt-get autoremove -y
```

## Paso 2: Configurar el Repositorio de Node.js 24 (NodeSource)

Añadimos el repositorio oficial para asegurarnos de obtener de forma directa la versión v24:

```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
```

## Paso 3: Instalar Node.js 24

El paquete oficial de NodeSource incluye tanto node como npm de manera conjunta. Ejecutamos la instalación:

```bash
sudo apt-get install -y nodejs
```

## Paso 4: Verificar la Instalación

Comprobamos que las versiones en el sistema sean las deseadas:

```bash
node -v
npm -v
```

(Debería devolver la versión v24.x.x de Node).

## Paso 5: Instalar PM2 Globalmente

Con el entorno de Node.js listo, procedemos a instalar el gestor de procesos globalmente en el sistema:

```bash
sudo npm i -g pm2
```

Para comprobar que el binario es correctamente reconocido por la terminal, ejecutamos:

```bash
pm2 ls
```

## Paso 6: Instalar y Configurar pm2-logrotate

Para prevenir problemas de espacio en el disco debido al crecimiento indefinido de los logs de la aplicación, instalamos el módulo de rotación:

```bash
# Instalar el módulo directamente a través de PM2
pm2 install pm2-logrotate

# Ajustar configuraciones recomendadas para producción (Ejemplo: Archivos de 50MB y retención de 7 días)
pm2 conf pm2-logrotate:max_size 50M
pm2 conf pm2-logrotate:retain 7
```