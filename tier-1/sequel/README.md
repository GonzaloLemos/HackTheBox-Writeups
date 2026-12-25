# Sequel

**Plataforma:** Hack The Box, Starting Point (Tier 1) · **Sistema:** Linux · **Servicio:** MariaDB/MySQL (3306/tcp) · **Fecha:** 24/10/2026

## Resumen

La máquina tenía una base de datos MariaDB que aceptaba al usuario `root` sin contraseña. Eso permitió conectarse y leer toda la información guardada.

## Reconocimiento

```
ping -c 4 10.129.95.232
```

![La máquina responde al ping](01-ping.png)

## Enumeración

```
nmap -p- --min-rate=1000 -T2 --open 10.129.95.232
```

- `-p-`: revisa todos los puertos.
- `--min-rate=1000`: envía al menos 1000 paquetes por segundo.
- `-T2`: plantilla de tiempos lenta.
- `--open`: muestra solo los puertos abiertos.

![Puerto 3306 abierto](02-nmap.png)

> **Nota:** `-T2` y `--min-rate=1000` se contradicen; el escaneo no fue sigiloso. Para bajar el ruido habría que sacar `--min-rate`.

El único puerto abierto era el 3306. Lo analicé en detalle:

```
nmap -p 3306 -sC -sV 10.129.95.232
```

![MariaDB 10.3.27](03-nmap-detalle.png)

El servicio era MariaDB 10.3.27.

## Análisis

MySQL/MariaDB a veces queda con el usuario `root` sin contraseña. La hipótesis fue conectarme directamente con ese usuario y sin clave.

## Explotación

```
mysql -u root -h 10.129.95.232 -P 3306
```

![Conexión como root sin contraseña](04-login.png)

El servidor me dejó entrar sin pedir contraseña.

## Evidencia de acceso

Recorrí las bases y encontré `htb`, con las tablas `config` y `users`:

```
SHOW DATABASES;
USE htb;
SHOW TABLES;
```

![Tablas de la base htb](05-tablas.png)

En la tabla `config` había una fila `flag` con la flag del laboratorio:

```
SELECT * FROM config;
```

*(Flag omitida.)*

## Vulnerabilidad

Base de datos con el usuario administrador sin contraseña, expuesta en la red.

- **CWE-306:** falta de autenticación en una función crítica.
- **CWE-287:** autenticación incorrecta.
- **OWASP Top 10 (2021):** A05, configuración de seguridad incorrecta.

No requiere ningún exploit: alcanza con el cliente oficial de MySQL.

## Impacto

Según lo que guarde la base (credenciales, datos de clientes, configuración), cualquiera que llegue al puerto podría leerla o modificarla, afectando a las aplicaciones que dependen de ella.

## Mitigación

1. **Asignar una contraseña robusta a `root`** y a todas las cuentas de la base.
2. **No exponer el puerto 3306** a redes no confiables; limitarlo a la red interna o a una VPN.
3. **Revisar los privilegios** de cada cuenta y aplicar el mínimo necesario.

## Aprendizajes

Practiqué la interacción con una base de datos desde la terminal (`SHOW DATABASES`, `USE`, `SHOW TABLES`, `SELECT`). También tuve un error de sintaxis por olvidarme el `;` al final, y me sirvió para acostumbrarme a cómo responde el cliente.
