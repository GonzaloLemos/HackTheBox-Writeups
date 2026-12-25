# Explosion

**Plataforma:** Hack The Box, Starting Point (Tier 0) · **Sistema:** Windows · **Servicio:** RDP (3389/tcp) · **Fecha:** 24/09/2026

## Resumen

La máquina tenía expuesto el escritorio remoto de Windows (RDP) y la cuenta `Administrator` no tenía contraseña. Eso daba control total del sistema, con sesión gráfica incluida. **Severidad: crítica.**

## Reconocimiento y enumeración

```
nmap -sC -sV -Pn 10.129.2.17
```

- `-sC`: ejecuta los scripts básicos de Nmap.
- `-sV`: detecta la versión de cada servicio.
- `-Pn`: trata al equipo como activo, aunque bloquee el ping, algo habitual en Windows.

```
PORT     STATE SERVICE       VERSION
135/tcp  open  msrpc         Microsoft Windows RPC
139/tcp  open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp  open  microsoft-ds?
3389/tcp open  ms-wbt-server Microsoft Terminal Services
| rdp-ntlm-info:
|   Target_Name: EXPLOSION
|   Product_Version: 10.0.17763
5985/tcp open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
```

- **3389 (RDP):** acceso remoto con interfaz gráfica.
- **445 (SMB):** archivos e impresoras compartidos.
- **5985 (WinRM):** administración remota de Windows.

## Análisis

RDP permite entrar al escritorio completo del equipo. La hipótesis fue que la cuenta de administrador predeterminada tuviera una contraseña débil o vacía.

## Explotación

```
xfreerdp /v:10.129.2.17 /u:Administrator /p:"" /cert:ignore
```

- `/v`: dirección del equipo.
- `/u`: usuario.
- `/p`: contraseña, en este caso vacía.
- `/cert:ignore`: omite el aviso de certificado autofirmado.

## Evidencia de acceso

Se abrió una sesión interactiva como `Administrator`, con el Server Manager en pantalla. En el escritorio estaba el archivo `flag.txt`. *(Flag omitida.)*

## Problemas que resolví en el camino

| Problema | Causa | Solución |
|---|---|---|
| El comando de Nmap fallaba en la terminal de Windows | Lo ejecuté en mi equipo, sin Nmap ni VPN, y con un error de sintaxis | Pasar a la terminal Linux conectada al laboratorio (Pwnbox) |
| RDP rechazaba la conexión | Sin `/u`, el cliente usó mi usuario local de Linux | Indicar `/u:Administrator` y `/p:""` |
| Bash respondía "No such file or directory" | Me faltó escribir `xfreerdp` al principio | Completar el comando |

## Vulnerabilidad

Cuenta administrativa sin contraseña, accesible por RDP.

- **CWE-521:** requisitos de contraseña débiles.
- **CWE-287:** autenticación incorrecta.

## Impacto

Acceso total e interactivo al sistema, con los máximos privilegios, para cualquiera que lo alcance por red.

## Mitigación

1. **Contraseñas robustas** (14 a 16 caracteres como mínimo) en todas las cuentas con privilegios.
2. **Bloquear el acceso remoto con contraseña vacía** mediante la directiva "Limit local account use of blank passwords to console logon only".
3. **Deshabilitar RDP** si no es necesario.
4. Si hace falta, **limitarlo por firewall** a equipos de administración o a una VPN con doble factor.
5. **Exigir NLA** (Network Level Authentication), para autenticar antes de abrir la sesión.

## Aprendizajes

Aprendí a usar RDP desde Linux y a leer los mensajes de error para encontrar la causa. También vi que una sola cuenta mal configurada alcanza para perder el control de todo un servidor.
