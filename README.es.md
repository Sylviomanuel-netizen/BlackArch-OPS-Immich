![BLACKARCH OPS | Immich](<BlackArch Ops_ Immich Server Banner.png>)

<h1 align="center">BlackArch OPS | Immich</h1>
<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>

<p align="center">
  <img alt="BlackArch" src="https://img.shields.io/badge/BlackArch-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=archlinux">
  <img alt="Arch Linux" src="https://img.shields.io/badge/Arch_Linux-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=archlinux">
  <img alt="Immich" src="https://img.shields.io/badge/Immich-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=immich">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=docker">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=postgresql">
  <img alt="Privacy" src="https://img.shields.io/badge/Privacy-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgMmw5IDR2NmMwIDUtNCA4LTkgMTAtNS0yLTktNS05LTEwVjZ6TTggMTJsMyAzIDUtNiIvPjwvc3ZnPg%3D%3D">
</p>

[English](README.md)

Guía independiente para desplegar y operar Immich como biblioteca privada de fotos y vídeos en BlackArch o Arch Linux.

> **PRESERVACIÓN PRIMERO:** Usa un directorio separado para instalaciones nuevas. No sobrescribas configuraciones activas, elimines volúmenes ni expongas una biblioteca privada sin evaluar las consecuencias. Immich no sustituye una estrategia completa de copias de seguridad.

## Resumen del proyecto

| **CAMPO** | **DETALLES** |
|:---|:---|
| Plataforma | BlackArch / Arch Linux |
| Despliegue | Docker Engine y complemento Compose |
| Acceso | HTTP local en puerto 2283 |
| Almacenamiento | Archivos persistentes y PostgreSQL |
| ML | Búsqueda inteligente, procesamiento facial y OCR compatibles |
| Protección | Acceso local, configuración privada, cifrado del anfitrión y copias independientes |
| Estado | Guía y registro histórico |

## 01 / Arquitectura

| **COMPONENTE** | **PROPÓSITO** |
|:---|:---|
| Servidor | Interfaz, API, cargas y tareas |
| Aprendizaje automático | Modelos de análisis de imágenes |
| PostgreSQL | Metadatos, usuarios y estado |
| Valkey | Caché y coordinación de tareas en el despliegue de referencia |
| Directorio multimedia | Originales y archivos generados |
| Cifrado del anfitrión | Protección en reposo si se configura y bloquea por separado |

Usa el archivo Compose oficial de la versión elegida. No reemplaces independientemente bases, extensiones ni imágenes de caché sin verificar compatibilidad.

## 02 / Requisitos

| **COMPROBACIÓN** | **COMANDO / ACCIÓN** |
|:---|:---|
| Arquitectura | `uname -m` |
| Docker | `docker version` |
| Compose | `docker compose version` |
| CPU y RAM | `lscpu` y `free -h` |
| Espacio | `df -h` |
| Puerto | `ss -ltn '( sport = :2283 )'` |
| Almacenamiento | Sistema de archivos local escribible para la base y capacidad multimedia suficiente |

Consulta los requisitos oficiales. Immich recomienda al menos 6 GB de RAM para un funcionamiento fluido; otros servicios y modelos pueden aumentar el consumo. Si falta Docker, sigue [ArchWiki Docker](https://wiki.archlinux.org/title/Docker) y el procedimiento de paquetes de Arch. El acceso al socket Docker equivale a privilegios elevados.

## 03 / Instalación nueva

Únicamente para un directorio nuevo y vacío. Las bibliotecas existentes requieren un plan de migración separado.

```bash
umask 077
mkdir -p "$HOME/Services/immich-new"
cd "$HOME/Services/immich-new"
```

Obtén `docker-compose.yml` y el archivo de entorno de ejemplo correspondientes a una versión estable desde la [guía oficial](https://docs.immich.app/install/docker-compose/). Guarda el archivo de entorno como `.env` y revisa ambos.

| **VARIABLE** | **CONFIGURACIÓN** |
|:---|:---|
| UPLOAD_LOCATION | Directorio multimedia, p. ej. `./library` |
| DB_DATA_LOCATION | Directorio local de base, p. ej. `./postgres` |
| IMMICH_VERSION | Versión compatible elegida |
| DB_PASSWORD | Secreto fuerte y único compatible con requisitos oficiales |
| DB_USERNAME / DB_DATABASE_NAME | Coherentes con Compose |
| TZ | Zona horaria si corresponde |

Protege `.env` con `chmod 600 .env`. No lo publiques.

En Compose, sustituye el mapeo de puerto publicado del servidor por el siguiente, manteniendo el resto de la configuración oficial:

```yaml
ports:
  - "127.0.0.1:2283:2283"
```

Comprueba otros puertos publicados y conserva las protecciones de red. Loopback no sustituye una revisión de acceso, especialmente en versiones antiguas de Docker.

Desde el directorio del despliegue:

```bash
docker compose config --quiet
docker compose up -d
docker compose ps
ss -ltn '( sport = :2283 )'
curl --noproxy '*' --fail --silent --show-error \
  --output /dev/null --write-out 'HTTP %{http_code}\n' \
  http://127.0.0.1:2283/
```

Abre `http://127.0.0.1:2283` desde el anfitrión y establece la cuenta administradora. Este diseño no permite acceso directo desde teléfono o LAN. Una respuesta HTTP comprueba accesibilidad, no integridad de la base ni de las copias.

## 04 / Controles operativos

Ejecuta desde el directorio correcto y confirma la identidad del proyecto Compose.

| **OPERACIÓN** | **COMANDO** |
|:---|:---|
| Estado | `docker compose ps` |
| Iniciar o reanudar | `docker compose up -d` |
| Detener sin eliminar | `docker compose stop` |
| Recursos | `docker stats --no-stream` |
| Registros recientes | `docker compose logs --tail=50 immich-server` |
| Validar configuración | `docker compose config --quiet` |

Evita eliminar volúmenes. Sanea registros antes de compartirlos. No reinicies servicios ajenos.

## 05 / Aprendizaje automático y privacidad

| **FUNCIÓN** | **RECOMENDACIÓN** |
|:---|:---|
| Búsqueda inteligente | Revisar modelo e idiomas |
| Reconocimiento facial | Activar según expectativas de privacidad |
| OCR | Verificar compatibilidad; el texto reconocido puede ser sensible |
| Tareas | Supervisar recursos y ajustar concurrencia con prudencia |
| ML remoto | Desactivar salvo necesidad autorizada; cambia el límite de privacidad |
| Aceleración | Seguir instrucciones específicas de la versión |

Configura desde administración y prueba primero con archivos no sensibles.

## 06 / Almacenamiento, seguridad y copias

| **CONTROL** | **RECOMENDACIÓN** |
|:---|:---|
| Red | Loopback por defecto; diseñar acceso remoto por separado |
| Cuentas | Credenciales fuertes y privilegios mínimos |
| Secretos | Archivos de entorno restringidos; no publicarlos |
| Cifrado en reposo | LUKS o equivalente configurado por separado |
| Copia multimedia | Conservar originales y directorios necesarios |
| Copia de base | Utilizar procedimiento oficial de Immich |
| Configuración | Conservar Compose y entorno de forma segura |
| Recuperación | Probar restauración en instancia independiente |

Son necesarias copias tanto de base como de archivos. Copiar una base en ejecución puede producir inconsistencias. Sigue la [guía oficial](https://docs.immich.app/administration/backup-and-restore/) de tu versión. El cifrado de disco no equivale a cifrado de extremo a extremo ni protege un anfitrión activo comprometido.

## 07 / Actualizaciones y recuperación

| **FASE** | **ACCIÓN** |
|:---|:---|
| Preparar | Registrar versión y leer requisitos de migración |
| Copia | Verificar copias recuperables de base y archivos |
| Actualizar | Seguir instrucciones oficiales de la versión |
| Validar | Comprobar contenedores, acceso, archivos y tareas |
| Regresión | Preservar evidencia y utilizar recuperación compatible |

## 08 / Despliegue histórico BLACKARCH OPS

| **COMPONENTE** | **ÚLTIMO ESTADO REGISTRADO** |
|:---|:---|
| Servidor Immich | Versión 3.3.5, salud reportada previamente |
| ML | v3, salud reportada previamente |
| PostgreSQL | Versión mayor 14, salud reportada previamente |
| Valkey | Versión mayor 9, salud reportada previamente |
| Acceso | Localhost puerto 2283 |
| Búsqueda / procesamiento facial / OCR | Configuración reportada previamente |
| Recuperación | Restauración completa no verificada |

Son notas históricas, no una recomendación de versión actual ni una instalación recién reproducida. No se distribuyen fotos, bases, credenciales ni configuraciones privadas.

## 09 / Diagnóstico

| **SÍNTOMA** | **RESPUESTA** |
|:---|:---|
| Sin conexión | Revisar servidor, puerto y listener |
| Base sin salud | Revisar registros y almacenamiento; no eliminar datos |
| Fallos de carga | Revisar espacio, permisos y configuración |
| Fallos ML | Revisar salud, memoria y compatibilidad |
| Actualización fallida | Detener cambios y consultar recuperación oficial |
| Cliente remoto sin acceso | Esperado con loopback; diseñar acceso autorizado aparte |

## Referencias e independencia

[Immich installation](https://docs.immich.app/install/docker-compose/) · [Requirements](https://docs.immich.app/install/requirements/) · [Environment variables](https://docs.immich.app/install/environment-variables/) · [Backup and restore](https://docs.immich.app/administration/backup-and-restore/) · [Search](https://docs.immich.app/features/searching/) · [System settings](https://docs.immich.app/administration/system-settings/) · [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/)

Consulta [Seguridad](SECURITY.md) y [Cambios](CHANGELOG.md). Guía independiente sin afiliación a Immich, BlackArch ni Arch Linux.

**BLACKARCH OPS | Alojar. Proteger. Preservar.**

[BLACKARCH OPS profile](https://github.com/Sylviomanuel-netizen) · [LUKS Encryption](https://github.com/Sylviomanuel-netizen/BlackArch-LUKS-Encryption) · [BlackArch Installation](https://github.com/Sylviomanuel-netizen/BlackArch-Installation-Guide) · [SimpleX](https://github.com/Sylviomanuel-netizen/BlackArch-OPS-SimpleX) · [English version](README.md)
