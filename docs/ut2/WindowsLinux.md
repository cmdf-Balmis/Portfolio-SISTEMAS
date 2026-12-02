# Windows y GNU/Linux: características y comparación

## Comparativa

| Criterio | Windows | GNU/Linux |
|---|---|---|
| Licencias | Predominantemente propietarias | Kernel libre; componentes y distribuciones con licencias variadas |
| Código fuente | Mayoritariamente cerrado | Gran parte del sistema es abierto |
| Instalación de software | Microsoft Store, instaladores, WinGet... | Repositorios y gestores de paquetes según distribución |
| Sistema de archivos frecuente | NTFS | ext4, Btrfs, XFS... |
| Organización de rutas | `C:\Users\...` | `/home/usuario/...` |
| Terminal | PowerShell, CMD | Bash, Zsh y otras shells |
| Actualizaciones | Windows Update y herramientas de fabricantes | Gestores de paquetes y mecanismos de cada distribución |
| Soporte | Microsoft y proveedores | Comunidades y empresas |

No se debe afirmar que «Linux no puede tener gráficos» ni que «Windows no tiene terminal»: ambos pueden utilizarse con GUI y CLI.

## Distribución, kernel y entorno de escritorio

- **Linux:** núcleo.
- **Distribución:** sistema completo empaquetado con el kernel, herramientas y software. Ej.: Ubuntu, Arch, CachyOS.
- **Entorno de escritorio:** componentes visuales. Ej.: GNOME, KDE Plasma, XFCE.

## Paquetes y repositorios

Un **paquete** contiene archivos e información para instalar un programa. Un **repositorio** almacena paquetes y metadatos. Un **gestor de paquetes** resuelve instalaciones, actualizaciones y dependencias.

```bash
# Ubuntu: actualizar índices y luego paquetes
sudo apt update
sudo apt upgrade

# Ubuntu: instalar un programa
sudo apt install git

# Arch: actualizar el sistema desde repositorios
sudo pacman -Syu

# Arch: instalar un paquete
sudo pacman -S git
```

**Atención:** estos comandos modifican el sistema real. En prácticas, prueba en una máquina virtual y revisa los mensajes.

## ¿Qué conviene elegir?

Depende de requisitos: aplicaciones necesarias, periféricos, experiencia del personal, recursos, licencias, soporte, coste total y seguridad. Para administrar servicios puede ser conveniente Linux; para programas empresariales concretos quizá se necesite Windows. **No existe un SO universalmente mejor.**
