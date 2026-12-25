# Dancing

**Plataforma:** Hack The Box, Starting Point (Tier 0) · **Sistema:** Windows · **Servicio:** SMB (445/tcp) · **Fecha:** 01/10/2026

## Resumen

La máquina tenía SMB, el protocolo que usa Windows para compartir archivos e impresoras, configurado de forma insegura: permitía entrar sin usuario ni contraseña (sesión nula). En una empresa real, cualquier persona conectada a la red podría leer archivos internos sin tener una cuenta.

> La IP cambia a lo largo del writeup porque reinicié la máquina varias veces. Lo explico en [Aprendizajes](#aprendizajes).

## Reconocimiento

```
ping -c 1 10.129.10.205
```

![La máquina responde al ping](01-ping.png)

El primer intento falló por un error de tipeo en la dirección. Al corregirla, la máquina respondió.

## Enumeración

```
sudo nmap -Pn -sC -sV -T4 10.129.10.205
```

- `-Pn`: saltea el ping inicial, para evitar un falso "host caído" si estuviera bloqueado.
- `-sC -sV`: corre los scripts básicos y detecta la versión de los servicios.
- `-T4`: acelera el escaneo.

![Puertos típicos de Windows](02-nmap.png)

Aparecieron puertos típicos de Windows: 135 (RPC), 139 y 445 (SMB) y 5985 (WinRM).

## Análisis

Con el puerto 445 abierto, la hipótesis fue que el servidor aceptara sesiones nulas. Si era así, iba a poder listar y abrir las carpetas compartidas sin credenciales.

## Explotación

```
smbclient -L //10.129.10.250/ -N
```

- `-L`: lista los recursos compartidos, en vez de conectarse a uno puntual.
- `-N`: no pide contraseña e intenta una conexión anónima.

![Recursos compartidos del servidor](03-shares.png)

Entre los recursos apareció uno llamado `WorkShares`.

## Evidencia de acceso

```
smbclient //10.129.10.250/WorkShares -N
```

![Contenido de WorkShares](04-workshares.png)

Adentro había dos carpetas de usuarios, `Amy.J` y `James.P`. En la primera encontré `worknotes.txt` y en la segunda, `flag.txt`:

![Carpeta de James.P](05-james.png)

Descargué el archivo con `get`, salí con `exit` y lo leí en mi equipo con `cat flag.txt`. *(Flag omitida.)*

## Vulnerabilidad

Sesión nula habilitada en SMB.

- **CWE-287:** autenticación incorrecta.
- **CWE-284:** control de acceso inadecuado.
- **OWASP Top 10 (2021):** A01, fallas en el control de acceso, y A07, fallas de identificación y autenticación.

No requiere ningún exploit: alcanza con un cliente SMB estándar para recorrer las carpetas y descargar archivos.

## Impacto

Cualquiera con acceso a la red interna podría leer documentos, notas de trabajo o información personal de los empleados.

## Mitigación

1. **Deshabilitar las sesiones nulas** y exigir siempre usuario y contraseña robusta para listar o abrir recursos compartidos.
2. **Restringir los permisos** de cada carpeta a quienes realmente la necesitan.
3. **No exponer el puerto 445** a redes no confiables.

## Aprendizajes

Entendí cómo funciona SMB y la diferencia entre listar los recursos (`-L`) y conectarse a uno. También vi que un simple error de configuración puede exponer información sensible, sin usar ningún exploit.

Durante el laboratorio perdía la conexión y creía que se había apagado la máquina, así que la reiniciaba, y por eso cambiaba la IP. Después descubrí que el problema era la VPN de mi máquina virtual. Me sirvió para aprender a revisar primero mi propia conexión antes de culpar al objetivo.
