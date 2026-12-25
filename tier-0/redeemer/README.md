# Redeemer

**Plataforma:** Hack The Box, Starting Point (Tier 0) · **Sistema:** Linux · **Servicio:** Redis (6379/tcp) · **Fecha:** 10/10/2026

## Resumen

La máquina tenía una base de datos Redis funcionando sin autenticación. Eso permitió conectarse y leer toda la información guardada, sin usuario ni contraseña.

## Reconocimiento

```
ping -c 4 10.129.16.109
```

![La máquina responde al ping](01-ping.png)

## Enumeración

```
nmap -p- --min-rate=1000 -T2 --open 10.129.16.109
```

- `-p-`: revisa todos los puertos, no solo los más comunes.
- `--min-rate=1000`: envía al menos 1000 paquetes por segundo.
- `-T2`: plantilla de tiempos lenta, pensada para generar menos tráfico.
- `--open`: muestra solo los puertos abiertos.

> **Corrección posterior:** `-T2` y `--min-rate=1000` se contradicen. La tasa mínima obliga a Nmap a ir rápido, así que este escaneo no fue sigiloso: terminó en 90 segundos. Para bajar el ruido habría que sacar `--min-rate`.

![Puerto 6379 abierto](02-nmap.png)

El único puerto abierto era el 6379, de Redis. Lo analicé en detalle:

```
nmap -p 6379 -sC -sV 10.129.16.109
```

![Redis 5.0.7](03-nmap-detalle.png)

El servicio era Redis 5.0.7.

## Análisis

Redis suele guardar información que después consultan otras aplicaciones y, si no se configura, puede no pedir clave. La hipótesis fue que iba a poder conectarme sin credenciales.

## Explotación

```
redis-cli -h 10.129.16.109
```

Probé con el comando `ping` y el servidor respondió `PONG`, sin pedir ninguna credencial:

![Conexión sin credenciales](04-acceso.png)

## Evidencia de acceso

Listé las claves guardadas:

```
10.129.16.109:6379> keys *
1) "temp"
2) "stor"
3) "numb"
4) "flag"
```

Con `get flag` leí el contenido de la última. *(Flag omitida.)*

## Vulnerabilidad

Falta de autenticación en un servicio de base de datos expuesto en la red.

- **CWE-306:** falta de autenticación en una función crítica.
- **CWE-284:** control de acceso inadecuado.
- **OWASP Top 10 (2021):** A01, fallas en el control de acceso, y A05, configuración de seguridad incorrecta.

No requiere ningún exploit: alcanza con conocer la IP y el puerto, y conectarse con el cliente oficial.

## Impacto

Según lo que guarde la base (sesiones, tokens, datos de clientes), podría significar un robo importante de información. También se podrían modificar o borrar datos y afectar a la aplicación que depende de Redis.

## Mitigación

1. **Activar la autenticación** con el parámetro `requirepass` en la configuración de Redis.
2. **Restringir el acceso por red:** que solo se llegue desde la red interna o por VPN, y bloquear el puerto 6379 en el firewall.

## Aprendizajes

No todos los servicios vienen con la seguridad activada. Dejar una base de datos expuesta sin contraseña es un error grave, porque cualquiera accede a la información como si fuera el administrador.
