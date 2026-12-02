# Virtualización y máquinas virtuales

## ¿Qué es virtualización?

Es una técnica para ejecutar sistemas informáticos **invitados** sobre recursos físicos compartidos, con un grado de aislamiento. Una **máquina virtual (VM)** puede tener CPU, RAM, disco y tarjeta de red virtuales, y permite probar otro SO sin sustituir el principal.

```text
Equipo físico (CPU, RAM, disco, red)
                 ↓
           HIPERVISOR
           ↙      ↘
      VM Windows  VM Ubuntu
       (guest)     (guest)
```

## Vocabulario esencial

| Término | Significado |
|---|---|
| **Host** | Equipo o entorno anfitrión que aporta recursos |
| **Guest** | SO invitado dentro de la VM |
| **Hipervisor** | Capa que administra máquinas virtuales |
| **Disco virtual** | Archivo/dispositivo que actúa como almacenamiento de la VM |
| **Snapshot** | Instantánea de un estado de la VM, según las posibilidades de la herramienta |

## Tipos de hipervisores

- **Tipo 1:** funciona directamente sobre el hardware como capa de virtualización (por ejemplo, Hyper-V en su arquitectura de hipervisor).
- **Tipo 2:** se instala como aplicación sobre un SO anfitrión (por ejemplo, VirtualBox).

## Práctica recomendada para la UT2

1. Crear una VM para **Ubuntu Server**.
2. Asignar recursos moderados sin comprometer el host.
3. Montar la ISO y arrancar.
4. Instalar el sistema y crear un usuario de prueba.
5. Comprobar `cat /etc/os-release` y el funcionamiento de la red.
6. Tomar una instantánea si el programa lo permite.
7. Documentar la instalación con capturas y explicar posibles errores.

## Beneficios y limitaciones

**Beneficios:** aprendizaje, aislamiento, repetición de pruebas, entornos paralelos y facilidad para ensayar actualizaciones.

**Limitaciones:** consumo real de recursos físicos, posibles diferencias respecto al hardware real, dependencia del anfitrión y necesidad de copias de seguridad independientes.

### ¿VM o dual boot?

La VM permite probar un sistema dentro de otro con menos riesgo para las particiones físicas. Dual boot implica instalar sistemas en discos/particiones y seleccionar uno al arrancar: requiere mayor atención al particionado y al gestor de arranque.
