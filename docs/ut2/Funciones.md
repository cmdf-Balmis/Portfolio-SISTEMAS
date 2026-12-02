# Funciones del sistema operativo

## Gestión de procesos

Un **proceso** es un programa en ejecución con recursos y estado propios. El sistema lo crea, planifica su ejecución y lo finaliza. Un **hilo** es una unidad de ejecución dentro de un proceso; distintos hilos de un mismo proceso pueden compartir memoria.

Los procesos pueden encontrarse, de forma simplificada, en estados como **nuevo**, **preparado**, **en ejecución**, **bloqueado/esperando** y **terminado**. El **planificador** elige qué proceso o hilo utiliza la CPU. Cuando se cambia de uno a otro se produce un **cambio de contexto**.

**Concurrencia ≠ paralelismo:** la concurrencia permite progresar en varias tareas alternándolas; el paralelismo supone ejecutar instrucciones al mismo tiempo en distintos núcleos o unidades de ejecución.

**Ejemplo:** el navegador espera una respuesta de red mientras el editor utiliza la CPU.

## Gestión de memoria

El SO asigna memoria a los procesos, la protege y la libera. La **RAM** almacena temporalmente datos e instrucciones en uso. La **memoria virtual** proporciona direcciones virtuales para cada proceso y permite mecanismos de protección y traducción; cuando hace falta, determinadas páginas pueden respaldarse en disco mediante paginación/intercambio. El disco no sustituye la velocidad de la RAM.

**Ejemplo:** tener demasiadas pestañas puede provocar lentitud si aumenta mucho el intercambio entre RAM y almacenamiento.

## Gestión de archivos y almacenamiento

Permite crear, abrir, guardar, renombrar y eliminar archivos. Organiza directorios y aplica permisos. El **sistema de archivos** determina cómo se almacenan y localizan los datos.

| Sistema de archivos | Uso frecuente |
|---|---|
| NTFS | Discos de Windows |
| ext4 | Particiones de muchas distribuciones Linux |
| Btrfs | Entornos Linux con funciones como instantáneas y subvolúmenes |
| FAT32 | Compatibilidad y algunas particiones de sistema EFI |

## Dispositivos, usuarios y seguridad

- **Entrada/salida:** coordina discos, red, pantalla, teclado e impresoras.
- **Controladores:** adaptan las operaciones a cada dispositivo.
- **Usuarios y grupos:** organizan identidades y permisos.
- **Aislamiento y protección:** restringen accesos a memoria y recursos.
- **Red:** ofrece servicios de comunicación a las aplicaciones.

### Mini ejemplo

Cuando guardas un documento: la aplicación solicita escribirlo → el SO comprueba permisos → el sistema de archivos localiza bloques → el controlador gestiona el dispositivo de almacenamiento.
