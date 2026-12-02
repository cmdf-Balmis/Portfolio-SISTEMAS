# Instalación de Linux: Ubuntu Server, Arch y CachyOS

Las tres opciones distribuyen Linux, pero **no tienen el mismo público ni el mismo instalador**. Antes de probar, utiliza una máquina virtual o disco de prácticas y lee la documentación específica de la versión elegida.

## Ubuntu Server

**Enfoque:** servidores y servicios de red, normalmente sin escritorio gráfico por defecto.

**Proceso habitual:** descargar ISO oficial → iniciar medio → elegir idioma/teclado → configurar red → escoger almacenamiento → crear usuario y equipo → instalar → reiniciar → actualizar.

Tras la instalación puedes administrar paquetes con `apt` y el sistema con herramientas de terminal. Para un servidor remoto es común SSH, que requiere configuración segura.

```bash
# Consulta de versión en muchas distribuciones
cat /etc/os-release

# Ubuntu: información general de red
ip a

# Ubuntu: refrescar los índices de paquetes
sudo apt update
```

Documentación: [tutorial oficial de Ubuntu Server](https://ubuntu.com/server/docs/tutorial/).

## Arch Linux

**Enfoque:** instalación personalizable y administración activa. La guía tradicional suele requerir más decisiones manuales: red, particiones, montaje, paquetes base, configuración regional, usuarios y gestor de arranque.

Existe además **`archinstall`**, herramienta de instalación guiada que simplifica parte del proceso. No confundas «Arch» con «solo instalación manual».

```bash
# En el entorno de instalación oficial de Arch,
# invoca el asistente si está disponible:
archinstall
```

> El comando anterior es ilustrativo; no ejecutarlo en un equipo de producción sin entender qué discos se van a modificar.

Documentación: [guía de instalación de Arch](https://wiki.archlinux.org/title/Installation_guide) y [archinstall](https://wiki.archlinux.org/title/Archinstall).

## CachyOS

**Enfoque:** distribución basada en Arch con énfasis en rendimiento y facilidad de instalación en equipos compatibles. Ofrece opciones de escritorio y utiliza herramientas del ecosistema Arch.

**Procedimiento general:** descargar ISO oficial → iniciar sesión live → abrir instalador → seleccionar idioma, teclado, discos, escritorio y usuario → aplicar cambios → reiniciar → actualizar.

Documentación: [Wiki de CachyOS](https://wiki.cachyos.org/).

## Tabla comparativa

| Aspecto | Ubuntu Server | Arch Linux | CachyOS |
|---|---|---|---|
| Objetivo habitual | Servicios/servidores | Personalización | Escritorio/rendimiento |
| Instalador | Guiado en modo texto | Manual o `archinstall` | Instalador guiado |
| Gestor de paquetes | APT | pacman | pacman y herramientas propias |
| Escritorio por defecto | Habitualmente no | Depende de la instalación | Seleccionable