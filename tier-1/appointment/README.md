# Appointment

**Plataforma:** Hack The Box, Starting Point (Tier 1) · **Sistema:** Linux · **Servicio:** HTTP (80/tcp) · **Fecha:** 23/10/2026

## Resumen

El sitio web tenía un formulario de login que no validaba lo que se escribía en el campo de usuario. Escribiendo una condición siempre verdadera, se pudo entrar sin conocer ninguna contraseña. Es una inyección SQL usada para saltear la autenticación.

## Reconocimiento

```
ping -c 4 10.129.48.255
```

![La máquina responde al ping](01-ping.png)

## Enumeración

```
nmap -p- --min-rate=1000 -T2 --open 10.129.48.255
```

- `-p-`: revisa todos los puertos.
- `--min-rate=1000`: envía al menos 1000 paquetes por segundo.
- `-T2`: plantilla de tiempos lenta.
- `--open`: muestra solo los puertos abiertos.

![Puerto 80 abierto](02-nmap.png)

> **Nota:** `-T2` y `--min-rate=1000` se contradicen; la tasa mínima manda, así que el escaneo no es sigiloso. Para bajar el ruido habría que sacar `--min-rate`.

El único puerto abierto era el 80. Lo analicé en detalle:

```
nmap -p 80 -sC -sV 10.129.48.255
```

![Apache y formulario de login](03-nmap-detalle.png)

Era un Apache 2.4.38 sobre Debian, y la página mostraba un formulario de login.

## Análisis

Con un login como única superficie, la vía de entrada no parecía un servicio mal configurado, sino la propia aplicación. La hipótesis fue una inyección SQL: si lograba meter una condición siempre verdadera en el campo de usuario, quizás la aplicación me dejara pasar sin contraseña válida.

## Explotación

En el campo de usuario escribí lo siguiente, y dejé cualquier valor en la contraseña:

```
admin' or '1'='1
```

La aplicación me dejó entrar directamente. Apareció una página de felicitaciones con la flag del laboratorio. *(Flag omitida.)*

## Vulnerabilidad

Inyección SQL en el formulario de login, usada como bypass de autenticación por tautología.

- **CWE-89:** inyección SQL.
- **CWE-287:** autenticación incorrecta.
- **OWASP Top 10 (2021):** A03, inyección.

La aplicación arma la consulta pegando directamente el texto del usuario, sin consultas parametrizadas ni saneo:

```sql
SELECT * FROM users WHERE username = '<usuario>' AND password = '<password>';
```

Al inyectar `admin' or '1'='1`, la condición `'1'='1'` siempre se cumple, así que la consulta devuelve una fila válida sin importar la contraseña.

## Impacto

Cualquiera que encuentre el formulario podría saltear la autenticación y entrar como un usuario legítimo. Según lo que maneje la aplicación (datos de clientes, paneles de administración), esto compromete la confidencialidad y la integridad de la información.

## Mitigación

1. **Usar consultas parametrizadas** (prepared statements), para que el motor trate la entrada siempre como un valor y nunca como código SQL.
2. **Validar y sanear la entrada**, limitando los caracteres permitidos y escapando los especiales.

## Aprendizajes

Entendí en la práctica qué es una inyección SQL y por qué es de las fallas más conocidas en aplicaciones web: alcanza con que la consulta se arme concatenando texto. No hizo falta ninguna herramienta automática; con el navegador y una sintaxis básica de SQL fue suficiente.
