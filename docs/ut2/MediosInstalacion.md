# Medios de instalación: ISO, Rufus y USB

## ¿Qué es una ISO?

Una **imagen ISO** es un archivo que representa el contenido de un medio óptico o una imagen de instalación. Se utiliza para distribuir instaladores de sistemas operativos. **Copiar el archivo ISO como documento a un USB no siempre crea un USB arrancable**: normalmente debe escribirse con una herramienta adecuada.

## Preparación previa

1. Verificar **CPU, RAM, almacenamiento, conectividad y firmware** compatibles.
2. Respaldar documentos importantes y comprobar la restauración.
3. Descargar la imagen desde la **web oficial**.
4. Comprobar la integridad de la descarga si el proveedor publica una suma SHA-256 o firma verificable.
5. Crear el USB arrancable; elegir el dispositivo correcto.
6. Arrancar desde el USB mediante menú de inicio del firmware.
7. Comprobar el destino de instalación **antes** de particionar.

## Herramientas

- **Rufus:** prepara USB arrancables en Windows, con opciones adecuadas al medio y firmware.
- **balenaEtcher:** herramienta gráfica de escritura de imágenes disponible en distintos sistemas.
- **Herramientas oficiales:** Microsoft Media Creation Tool para medios Windows cuando corresponda.
- **Máquinas virtuales:** permiten montar la ISO directamente, sin necesidad de USB físico.

## Conceptos adicionales

- **Live USB:** inicia un entorno temporal, frecuente en distribuciones Linux.
- **Instalación limpia:** prepara un sistema nuevo, normalmente sobre una partición vacía o formateada.
- **Dual boot:** permite elegir entre varios sistemas operativos en el arranque; requiere planificación cuidadosa.

> [!WARNING]
> La escritura de un USB de instalación suele **borrar el contenido del pendrive**. Comprueba capacidad y nombre del dispositivo antes de comenzar.

### Fuentes oficiales

- [Rufus](https://rufus.ie/)
- [Descargas de Ubuntu](https://ubuntu.com/download)
- [Descarga de Arch Linux](https://archlinux.org/download/)
- [Microsoft: descargar Windows 11](https://www.microsoft.com/software-download/windows11)