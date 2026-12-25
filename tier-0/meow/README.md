# Meow

**Plataforma:** Hack The Box, Starting Point (Tier 0) · **Sistema:** Linux · **Servicio:** Telnet (23/tcp) · **Fecha:** 16/09/2026

## Resumen

La máquina tenía abierto Telnet, un servicio antiguo de conexión remota, que permitía entrar directo a la cuenta de administrador (`root`) sin contraseña. En una empresa real, cualquiera que llegara a esa IP podría tomar el control total del equipo en segundos.

## Reconocimiento

Me conecté a la VPN de Hack The Box y comprobé con un ping que la máquina respondía:

```
ping 10.129.198.253
```

## Enumeración

```
nmap -sV -sC 10.129.198.253
```

- `-sV`: intenta averiguar la versión del programa que corre en cada puerto.
- `-sC`: ejecuta los scripts básicos de Nmap para sacar más información.

```
Not shown: 999 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
23/tcp open  telnet  Linux telnetd
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

Había un solo puerto abierto: el 23, de Telnet.

## Análisis

Como Telnet era el único servicio expuesto, el camino de entrada tenía que ser ese. La hipótesis fue que una mala configuración permitiera iniciar sesión sin credenciales.

## Explotación

```
telnet 10.129.198.253
```

Cuando el sistema pidió el usuario, escribí `root`. No pidió contraseña y entré a la consola como administrador.

## Evidencia de acceso

![whoami devuelve root](01-whoami.png)

Después listé los archivos con `ls` y leí la flag con `cat flag.txt`. *(Flag omitida.)*

## Vulnerabilidad

Falta de autenticación en una cuenta administrativa expuesta por Telnet.

- **CWE-306:** falta de autenticación en una función crítica.
- **CWE-319:** transmisión de información sensible en texto plano.
- **OWASP Top 10 (2021):** A05, configuración de seguridad incorrecta, y A07, fallas de identificación y autenticación.

Se puede explotar sin herramientas complejas: alcanza con conocer la IP e ingresar el usuario `root`. Además, Telnet no cifra el tráfico.

## Impacto

Acceso total al equipo para cualquiera que lo alcance por red, con riesgo de pérdida de archivos, robo de información confidencial o secuestro de datos (ransomware).

## Mitigación

1. **Reemplazar Telnet por SSH**, que cifra la conexión y es el estándar para administrar equipos por terminal.
2. **Asignar una contraseña robusta a `root`** o, mejor, bloquear su acceso remoto y entrar con un usuario común.

## Aprendizajes

Entendí de forma práctica cómo entra un atacante cuando encuentra un puerto abierto, y qué significa cada salida de la consola. No siempre hace falta un ataque complejo: a veces, dejar una clave vacía deja la puerta abierta de par en par.
