# Crocodile

**Plataforma:** Hack The Box, Starting Point (Tier 1) · **Sistema:** Linux · **Servicios:** FTP (21/tcp) y HTTP (80/tcp) · **Fecha:** 25/10/2026

## Resumen

Dos fallas encadenadas. Primero, un FTP anónimo que exponía una lista de usuarios y una de contraseñas. Segundo, un panel de login web sin límite de intentos, que aceptó una de esas combinaciones. Con eso se llegó al panel de administración.

## Reconocimiento

```
ping -c 10 10.129.1.15
```

![La máquina responde al ping](01-ping.png)

## Enumeración

```
nmap -sV -sC -p- 10.129.1.15 -oN nmap_crocodile.txt
```

- `-sV`: detecta la versión de cada servicio.
- `-sC`: ejecuta los scripts básicos de Nmap.
- `-p-`: revisa todos los puertos.
- `-oN`: guarda el resultado en un archivo.

![FTP anónimo y sitio web](02-nmap.png)

Dos puertos abiertos:

- **21 (FTP):** vsftpd 3.0.3, con login anónimo permitido y dos archivos: `allowed.userlist` y `allowed.userlist.passwd`.
- **80 (HTTP):** Apache 2.4.41, con una plantilla web "Smash".

## Análisis

Los nombres `allowed.userlist` y `allowed.userlist.passwd` parecían una lista de usuarios y sus contraseñas. La hipótesis fue reutilizarlas en algún panel de login del sitio web, ya que no había otro servicio donde usarlas.

## Explotación

Me conecté al FTP de forma anónima (usuario `anonymous`, contraseña vacía) y descargué los dos archivos:

```
ftp 10.129.1.15
get allowed.userlist
get allowed.userlist.passwd
bye
```

![Descarga por FTP](03-ftp.png)

> En el primer intento la sesión se cortó por el timeout de inactividad del FTP (300 s). Al reconectar y no demorarme, la descarga salió bien.

Al leerlos, tenía cuatro usuarios y cuatro contraseñas sueltas. *(Credenciales omitidas.)*

Para encontrar dónde usarlas, busqué archivos y carpetas en el sitio web:

```
gobuster dir -u http://10.129.1.15 -w /usr/share/wordlists/dirb/common.txt -x php,html,txt
```

- `dir`: modo de fuerza bruta de directorios y archivos.
- `-u`: la URL objetivo.
- `-w`: la lista de palabras.
- `-x`: extensiones a probar (`.php`, `.html`, `.txt`).

Apareció `login.php`. Probé el usuario `admin` con cada contraseña de la lista y una de ellas dio acceso.

## Evidencia de acceso

El login llevó al panel de administración (`dashboard`), donde estaba la flag del laboratorio. *(Flag omitida.)*

## Vulnerabilidad

FTP anónimo que expone credenciales, sumado a un login web sin protección contra fuerza bruta.

- **CWE-522:** credenciales insuficientemente protegidas.
- **CWE-307:** falta de restricción de intentos de autenticación.
- **OWASP Top 10 (2021):** A05, configuración de seguridad incorrecta, y A07, fallas de identificación y autenticación.

## Impacto

Cualquiera que encuentre la IP podría leer las credenciales del FTP y usarlas en el panel. Según las funciones del panel, esto puede derivar en el control total de la aplicación o en el robo de datos de clientes.

## Mitigación

1. **Deshabilitar el FTP anónimo** o, si hace falta, asegurarse de que no exponga archivos sensibles.
2. **Limitar los intentos de login** (bloqueo temporal, captcha, rate limiting).
3. **Cambiar las contraseñas por defecto o reutilizadas** y no dejarlas en texto plano en recursos accesibles.

## Aprendizajes

Vi cómo dos fallas menores, encadenadas, derivan en un compromiso completo: por separado parecen de bajo riesgo, pero juntas llevaron directo al panel. También me quedó claro revisar cualquier archivo accesible en un servicio anónimo, por inofensivo que parezca el nombre.
