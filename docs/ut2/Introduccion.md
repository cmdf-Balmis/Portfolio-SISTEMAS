# ¿Qué es un sistema operativo? Evolución histórica

## Definición

Un **sistema operativo (SO)** es el conjunto de programas que administra los recursos del equipo y ofrece servicios a otros programas y a los usuarios. Se ocupa de gestionar procesos, memoria, almacenamiento, dispositivos, usuarios y permisos.

```text
          USUARIO
             ↓
  APLICACIONES (editor, navegador...)
             ↓
 SISTEMA OPERATIVO (kernel y servicios)
             ↓
 HARDWARE (CPU, RAM, SSD, red, GPU)
```

**Ejemplo real.** Cuando abres Visual Studio Code, el SO crea un proceso, reserva memoria, permite leer y guardar archivos y coordina las operaciones de entrada/salida. **Programa** significa instrucciones almacenadas; **proceso** es una instancia del programa en ejecución.

## Evolución histórica

| Período orientativo | Evolución | Consecuencia |
|---|---|---|
| Primeros ordenadores, años 40–50 | Uso directo y operaciones muy manuales | Escasa automatización |
| Años 50–60 | Procesamiento **por lotes** (*batch*) | Se agrupan trabajos para ejecutarlos sin interacción continua |
| Años 60–70 | **Multiprogramación** y **tiempo compartido** | Varios programas permanecen disponibles y varios usuarios pueden interactuar |
| Años 70–80 | UNIX y expansión de ordenadores personales | Se consolidan entornos de uso general |
| Años 80–90 | MS-DOS y expansión de interfaces gráficas | Mayor accesibilidad para usuarios finales |
| Desde 1991 | Desarrollo del kernel Linux | Crecimiento de distribuciones GNU/Linux |
| Siglo XXI | Móviles, virtualización y computación en la nube | Más dispositivos, aislamiento y servicios escalables |

Estas etapas **se solapan**. Los sistemas por lotes no desaparecieron por completo al aparecer los escritorios gráficos.

## Kernel, interfaz y aplicaciones

- **Kernel o núcleo:** parte central que proporciona mecanismos de gestión de recursos e interacción con hardware.
- **Interfaz:** puede ser gráfica (GUI) o de comandos (CLI).
- **Shell:** intérprete de comandos, por ejemplo Bash, Zsh o PowerShell.
- **Driver o controlador:** permite que el sistema interactúe con un dispositivo.


