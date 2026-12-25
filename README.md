# HackTheBox - Writeups

Resolución documentada de laboratorios de [Hack The Box](https://www.hackthebox.com) (Starting Point), con los comandos explicados y las medidas para corregir cada falla.

Soy **Gonzalo Lemos**, estudiante avanzado de la Licenciatura en Seguridad Informática (Universidad Siglo 21), de San Juan, Argentina. Me interesan el análisis de vulnerabilidades, la seguridad de redes y las auditorías de seguridad.

[LinkedIn](https://www.linkedin.com/in/gonzalo-lemos-92a7632bb)

## Tier 0

| Máquina | Sistema | Servicio | Falla encontrada |
|---|---|---|---|
| [Meow](tier-0/meow/) | Linux | Telnet (23) | Acceso como `root` sin contraseña |
| [Fawn](tier-0/fawn/) | Linux | FTP (21) | Acceso anónimo habilitado |
| [Dancing](tier-0/dancing/) | Windows | SMB (445) | Sesión nula con acceso a carpetas compartidas |
| [Redeemer](tier-0/redeemer/) | Linux | Redis (6379) | Base de datos sin autenticación |
| [Explosion](tier-0/explosion/) | Windows | RDP (3389) | Cuenta `Administrator` sin contraseña |

## Tier 1

| Máquina | Sistema | Servicio | Falla encontrada |
|---|---|---|---|
| [Appointment](tier-1/appointment/) | Linux | HTTP (80) | Inyección SQL en el login |
| [Sequel](tier-1/sequel/) | Linux | MariaDB (3306) | Base de datos con `root` sin contraseña |
| [Crocodile](tier-1/crocodile/) | Linux | FTP (21) + HTTP (80) | FTP anónimo + login sin límite de intentos |
| [Responder](tier-1/responder/) | Windows | HTTP (80) + WinRM (5985) | Inclusión de archivos y captura de hash |

## Cómo está armado cada writeup

1. Resumen
2. Reconocimiento y enumeración
3. Análisis
4. Explotación y evidencia
5. Vulnerabilidad, impacto y mitigación
6. Aprendizajes

## Aviso

Todo se hizo en máquinas de práctica de Hack The Box, dentro de su plataforma. Las flags no están publicadas. Estas técnicas solo deben usarse en sistemas propios o con autorización escrita.
