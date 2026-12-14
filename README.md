# Práctica 1.5 — Despliegue de servidor web con HTTPS

## 1. Objetivo

Desplegar un servidor web LAMP en una instancia EC2 de AWS y configurar HTTPS mediante un certificado SSL/TLS gratuito de Let's Encrypt.

Para ello se utilizan:
- Apache como servidor web.
- PHP para ejecutar aplicaciones web.
- MySQL como gestor de bases de datos.
- No-IP para disponer de un dominio gratuito.
- Certbot para obtener e instalar el certificado SSL/TLS.

## 2. Procedimiento de ejecución

### Paso 1. Descargar el repositorio

```bash
git clone https://github.com/IzanGarciaMartin/practica1.5Despliegue.git
cd practica1.5Despliegue
```

### Paso 2. Preparar el servidor LAMP

Consultar los scripts disponibles:

```bash
ls scripts/
```

Ejecutar el script de instalación LAMP incluido en el repositorio, si todavía no está instalado:

```bash
sudo bash scripts/NOMBRE_DEL_SCRIPT.sh
```

El entorno debe disponer de Apache, PHP y MySQL.

Comprobar Apache:

```bash
sudo systemctl status apache2
```

### Paso 3. Configurar el VirtualHost de Apache

Consultar los archivos de configuración:

```bash
ls conf/
```

Revisar el VirtualHost para que Apache sirva la web utilizando el dominio de No-IP.

El nombre del dominio debe coincidir con el que se utilizará posteriormente para solicitar el certificado.

Comprobar la configuración:

```bash
sudo apache2ctl configtest
```

Resultado esperado:

```text
Syntax OK
```

### Paso 4. Configurar el dominio en No-IP

1. Acceder a No-IP.
2. Crear o utilizar un hostname gratuito.
3. Asociarlo a la dirección IP pública de la instancia EC2.
4. Comprobar que el dominio resuelve a la IP correcta.

Comprobación:

```bash
nslookup TU_DOMINIO
```

La dirección obtenida debe coincidir con la IP pública de la instancia.

### Paso 5. Instalar Certbot

En esta práctica se utiliza Snap para instalar Certbot.

Consultar si Snap está disponible:

```bash
snap version
```

Si es necesario, instalarlo:

```bash
sudo apt update
sudo apt install snapd -y
```

Instalar Certbot:

```bash
sudo snap install --classic certbot
```

Crear el enlace para poder ejecutar Certbot:

```bash
sudo ln -s /snap/bin/certbot /usr/bin/certbot
```

Comprobar la instalación:

```bash
certbot --version
```

### Paso 6. Obtener e instalar el certificado HTTPS

Ejecutar:

```bash
sudo certbot --apache -d TU_DOMINIO
```

Durante el proceso:
1. Introducir un correo electrónico.
2. Aceptar las condiciones del servicio.
3. Completar la validación del dominio.
4. Seleccionar la opción de redirección HTTP a HTTPS cuando se solicite.

Certbot se encarga de obtener el certificado de Let's Encrypt y configurar Apache para utilizarlo.

Los certificados quedan almacenados en:

```text
/etc/letsencrypt/live/TU_DOMINIO/
```

Archivos principales:
- `fullchain.pem`: certificado y cadena de certificados.
- `privkey.pem`: clave privada.

### Paso 7. Comprobar HTTPS

Comprobar la configuración de Apache:

```bash
sudo apache2ctl configtest
```

Comprobar el servicio:

```bash
sudo systemctl status apache2
```

Comprobar la conexión HTTPS:

```bash
curl -I https://TU_DOMINIO
```

Acceder desde el navegador:

```text
https://TU_DOMINIO
```

El navegador debe mostrar una conexión segura, sin advertencias de certificado.

### Paso 8. Comprobar la redirección HTTP

```bash
curl -I http://TU_DOMINIO
```

Se debe obtener una respuesta de redirección, normalmente `301 Moved Permanently`, hacia HTTPS.

## 3. Renovación automática del certificado

Los certificados de Let's Encrypt tienen una validez limitada. Certbot permite renovarlos automáticamente.

Comprobar el temporizador:

```bash
sudo systemctl status snap.certbot.renew.timer
```

Consultar los certificados instalados:

```bash
sudo certbot certificates
```

Probar la renovación sin modificar los certificados reales:

```bash
sudo certbot renew --dry-run
```

Si la prueba termina correctamente, la renovación automática está preparada.

## 4. Problemas frecuentes

| Problema | Posible solución |
|---|---|
| El dominio no resuelve | Comprobar la configuración DNS de No-IP y la IP pública. |
| Certbot no puede validar el dominio | Comprobar que el dominio apunta a la instancia y que Apache responde por HTTP. |
| Error al instalar el certificado | Revisar el VirtualHost y la configuración de Apache. |
| Apache no arranca | Ejecutar `sudo apache2ctl configtest` y revisar los errores. |
| No funciona HTTPS | Comprobar que el certificado existe y que Apache tiene habilitado SSL. |
| Falla la renovación | Ejecutar `sudo certbot renew --dry-run` y revisar el temporizador. |

## 5. Diferencias respecto a la práctica 1.4

| Práctica 1.4 | Práctica 1.5 |
|---|---|
| Certificado autofirmado. | Certificado de Let's Encrypt. |
| Generación mediante OpenSSL. | Obtención mediante Certbot. |
| El navegador muestra advertencia. | El navegador reconoce el certificado. |
| Configuración manual de Apache. | Certbot puede configurar Apache automáticamente. |
| No tiene renovación automática integrada. | Certbot permite renovar automáticamente. |

## 6. Evidencias

- Servidor LAMP funcionando.
- Grupo de seguridad de AWS.
- Dominio configurado en No-IP.
- Certbot instalado.
- Conexión HTTPS.
- Detalles del certificado HTTPS.

## 7. Uso de inteligencia artificial

Se ha utilizado inteligencia artificial como herramienta de apoyo para revisar scripts, resolver dudas sobre comandos y configuración del servidor, y solucionar errores durante el despliegue.

La configuración y las comprobaciones se han realizado sobre la instancia EC2.
