# Arranque (boot), BIOS/UEFI y MBR/GPT

## ¿Qué ocurre al encender el ordenador?

```text
Encendido
   ↓
Firmware BIOS o UEFI → inicialización y comprobaciones iniciales (POST)
   ↓
Selección del dispositivo/opción de arranque
   ↓
Gestor de arranque (Windows Boot Manager, GRUB, systemd-boot...)
   ↓
Carga del kernel
   ↓
Servicios, sistema de inicio y pantalla de acceso
```

Este esquema representa un arranque de PC **simplificado**; varía con la arquitectura y configuración.

## BIOS y UEFI

- **BIOS:** firmware clásico de PC, asociado habitualmente al arranque heredado.
- **UEFI:** interfaz de firmware moderna con soporte para aplicaciones de arranque, particiones de sistema EFI y funciones como Secure Boot (si está disponible y configurado).
- **POST:** comprobaciones iniciales del hardware.
- **Bootloader:** prepara o inicia la carga del sistema operativo.

## MBR y GPT

**MBR y GPT son esquemas de particiones**, no firmware ni sistemas operativos.

| Característica | MBR | GPT |
|---|---|---|
| Modelo | Esquema tradicional | Esquema moderno |
| Particiones | Hasta 4 primarias; ampliable con extendida/lógicas | Habitualmente 128 particiones en Windows |
| Límite típico | ≈ 2 TiB con sectores de 512 bytes | Mucho mayor |
| Redundancia/metadatos | Tabla principal tradicional | Cabecera y tabla de respaldo, CRC |
| Asociación habitual | BIOS heredada | UEFI |

La instalación habitual de Windows 11 usa **UEFI y GPT** para el disco del sistema. Algunas combinaciones distintas son posibles en otras plataformas y sistemas.

## Particiones y sistemas de archivos

- **Partición:** división lógica del espacio de un disco.
- **Formato/sistema de archivos:** estructura usada para guardar datos dentro de una partición.
- **ESP (EFI System Partition):** partición utilizada para archivos de arranque UEFI.

> [!WARNING]
> Crear, borrar o formatear particiones puede eliminar datos. No experimentes con un disco que contenga información importante sin copia verificada.
