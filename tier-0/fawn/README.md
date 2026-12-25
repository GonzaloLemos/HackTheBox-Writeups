# Fawn

**Plataforma:** Hack The Box, Starting Point (Tier 0) · **Sistema:** Linux · **Servicio:** FTP (21/tcp) · **Fecha:** 30/09/2026

## Resumen

El único puerto abierto era el 21, de FTP. El servicio aceptaba el usuario `anonymous` sin contraseña y permitía listar y descargar archivos.

## Reconocimiento

```
ping -c 4 10.129.5.196
```

![La máquina responde al ping](01-ping.png)

## Enumeración

```
sudo nmap -p- --open -sS --min-rate 2000 -Pn -n -oN puertos.txt 10.129.5.196
```

- `-p-`: analiza todos los puertos TCP, del 1 al 65535.
- `--open`: muestra solo los puertos abiertos.
- `-sS`: escaneo SYN, que no completa la conexión.
- `--min-rate 2000`: envía al menos 2000 paquetes por segundo.
- `-Pn`: asume que el equipo está activo y saltea el sondeo previo.
- `-n`: no resuelve nombres DNS.
- `-oN puertos.txt`: guarda el resultado en un archivo.

![Puerto 21 abierto](02-nmap.png)

Un segundo escaneo, con detección de versión y scripts, mostró vsftpd 3.0.3 y el acceso anónimo habilitado:

![Detalle del servicio FTP](03-nmap-detalle.png)

## Análisis

Con FTP como único servicio, la vía de entrada era conectarse directamente y comprobar si aceptaba acceso anónimo y qué archivos exponía.

## Explotación

```
ftp 10.129.5.196
```

Usé el usuario `anonymous` y dejé la contraseña vacía:

![Inicio de sesión anónimo aceptado](04-acceso.png)

## Evidencia de acceso

Listé los archivos con `ls`, descargué `flag.txt` con `get` y cerré la conexión con `bye`:

![Descarga del archivo](05-descarga.png)

Por último, leí el archivo en mi equipo con `cat flag.txt`. *(Flag omitida.)*

## Vulnerabilidad

El servicio FTP permite acceso anónimo y expone archivos a cualquiera que conozca la IP.

- **CWE-306:** falta de autenticación en una función crítica.
- **CWE-284:** control de acceso inadecuado.

## Impacto

Personas no autorizadas podrían leer y extraer información de la organización. Si el servicio también permitiera escribir, podrían modificarla. Además, los datos obtenidos pueden servir como punto de partida para otros ataques.

## Mitigación

1. Deshabilitar el acceso anónimo cuando no sea estrictamente necesario.
2. Exigir autenticación para acceder a los archivos.
3. Limitar los permisos de lectura y descarga según el usuario.
4. No publicar información sensible por FTP.
5. Usar transferencias cifradas y autenticadas, como SFTP.

## Aprendizajes

Practiqué el recorrido completo: reconocimiento, identificación de un puerto con Nmap e interacción con FTP. También comprobé cómo una configuración que admite acceso anónimo deja archivos al alcance de cualquiera.
