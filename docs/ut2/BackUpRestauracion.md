# Copias de seguridad, imágenes y restauración

## ¿Para qué sirve una copia de seguridad?

Un **backup** es una copia recuperable de datos preparada para limitar pérdidas por borrado accidental, fallos de disco, errores de configuración, malware u otros incidentes.

## Modalidades de backup

| Tipo | Qué incluye | Restauración habitual |
|---|---|---|
| **Completa** | Todos los archivos seleccionados | Recuperar esa copia |
| **Incremental** | Cambios desde la última copia relevante | Completa inicial + cadena de incrementales necesarios |
| **Diferencial** | Cambios desde la última completa | Completa inicial + última diferencial |

**Ejemplo:** copia completa el domingo; incremental lunes y martes. Para recuperar el estado del martes, normalmente necesitas la completa del domingo y ambos incrementales. Si las copias del lunes y martes fueran diferenciales, necesitarías la completa del domingo y la diferencial del martes.

## Imagen del sistema

Una **imagen** representa el estado de los discos o particiones incluidos: puede abarcar sistema operativo, programas, configuración y archivos. Su capacidad de restauración depende de la herramienta y del contenido respaldado. No es lo mismo que copiar solo una carpeta de documentos.

## Regla 3-2-1

- **3 copias** de los datos, incluida la original.
- **2 medios o tipos de soporte**.
- **1 copia fuera del lugar principal**.

Como medida adicional, conviene disponer de una copia desconectada o protegida ante modificaciones y **probar la restauración**.

## ¿Cómo se restaura?

1. Identificar qué se ha perdido: archivo, configuración o sistema completo.
2. Seleccionar una **copia válida** y la herramienta correspondiente.
3. Asegurar el destino correcto y evitar sobreescribir datos buenos.
4. Ejecutar restauración.
5. **Verificar** archivos, servicios y funcionamiento.

### Opciones habituales de recuperación de Windows

| Técnica | Uso principal |
|---|---|
| Restaurar archivos | Recuperar documentos respaldados |
| Punto de restauración | Revertir ciertos cambios del sistema; **no equivale a backup personal completo** |
| Reparación de inicio / WinRE | Diagnosticar y reparar determinados problemas de arranque |
| Restaurar imagen | Recuperar los volúmenes respaldados |
| Reinstalación | Instalar nuevamente el SO |

**Diferencias importantes:** un *punto de restauración* no es una imagen completa. Una *instantánea de VM* tampoco sustituye a una copia independiente.

## Actualización y recuperación

Antes de aplicar cambios importantes: comprobar compatibilidad → hacer backup → actualizar → comprobar servicios → definir plan de reversión cuando sea posible. No todos los cambios pueden deshacerse automáticamente.

### Fuente oficial

[Microsoft: copias de seguridad y recuperación en Windows](https://support.microsoft.com/en-us/windows/experience/backup-recovery/backup-restore-and-recovery-in-windows)