***

## 1) Historia de los S.O.

La evolución de los sistemas operativos se divide en generaciones marcadas por el avance del hardware:

* Primera Generación (1945-1955): Tubos de Vacío. No existían los S.O. Los programadores interactuaban directamente con el hardware mediante tableros de cableado. El tiempo de cómputo era ineficiente.

* Segunda Generación (1955-1965): Transistores y Procesamiento por Lotes. Aparecen los primeros S.O. primitivos (como FMS e IBSYS). Los trabajos se agrupaban en cintas magnéticas (lotes) para ejecutarse uno tras otro, reduciendo el tiempo de espera.

* Tercera Generación (1965-1980): Circuitos Integrados y Multiprogramación. Nace la multiprogramación (varios programas en memoria a la vez para que la CPU nunca esté ociosa) y el tiempo compartido (múltiples usuarios interactuando simultáneamente). Se consolida el desarrollo de UNIX.

* Cuarta Generación (1980-Presente): Computadoras Personales. La llegada de los microprocesadores masificó las PCs. Surgen S.O. comerciales con interfaces gráficas (GUI) accesibles como MS-DOS, Windows y macOS, junto con el auge de Linux.

* Sistemas Modernos y la Nube (Siglo XXI): Los S.O. evolucionan hacia la movilidad (iOS, Android) y la virtualización. En la nube, los S.O. tradicionales se adaptan para gestionar contenedores (Docker/Kubernetes) y recursos hiperdistribuidos de manera abstracta.

***

## 2) Estructura de los S.O.

La arquitectura interna de un sistema operativo determina cómo se organizan sus componentes y cómo se comunican con el hardware.


| Capa del Sistema | Componentes / Funciones |
| :--- | :--- |
| **Aplicaciones de Usuario** | Programas, navegadores, herramientas de software. |
| **Interfaz de Usuario** | API (Llamadas al Sistema / Syscalls). |
| **NÚCLEO (Kernel)** | Gestión de CPU, Memoria, Archivos y Dispositivos. |
| **HARDWARE** | Componentes físicos (Procesador, RAM, Disco Duro). |

* **Núcleo (Kernel):** El componente central que se ejecuta con los máximos privilegios (modo supervisor). Administra directamente la CPU, la memoria y los periféricos.

* **Administrador de Procesos:** Crea, planifica y finaliza los procesos, asignando los tiempos de ejecución en la CPU.

* **Administrador de Memoria:** Controla el espacio de memoria RAM asignado a cada aplicación, gestionando la memoria virtual cuando la capacidad física 
se agota.

* **Sistema de Archivos:** Organiza y estructura la información en almacenamiento secundario (discos duros, SSD) en forma de archivos y directorios.

* **Manejadores de Dispositivos (Drivers):** Software intermedio que permite al S.O. comunicarse con el hardware específico de forma estandarizada.

* **Llamadas al Sistema (System Calls):** La interfaz o "puente" que las aplicaciones utilizan para solicitar servicios directamente al núcleo del S.O.

***

## 3) Interfaces de comandos locales (CLI)

Las interfaces de línea de comandos permiten interactuar con el sistema operativo mediante texto, ofreciendo automatización y control avanzado de recursos.

### _**a) cmd (Símbolo del sistema)**_

* **Origen:** Heredero directo de MS-DOS en sistemas operativos Windows.

* **Enfoque:** Orientado a la compatibilidad con sistemas legados y tareas de mantenimiento básicas.

* **Sintaxis:** Basada en comandos simples de texto plano (ej. dir, copy, del). No distingue entre mayúsculas y minúsculas.

* **Limitación:** Capacidades de programación (scripts .bat) muy limitadas y rudimentarias en comparación con las herramientas modernas.

### _**b) bash (Bourne Again Shell)**_

* **Origen:** El intérprete de comandos estándar por defecto en la gran mayoría de distribuciones Linux y macOS (históricamente).

* **Enfoque:** Diseñado bajo la filosofía UNIX: herramientas pequeñas y especializadas que hacen una sola cosa bien y se conectan entre sí mediante tuberías (|).

* **Sintaxis:** Basada en texto y flujos de caracteres. Distingue estrictamente entre mayúsculas y minúsculas.

* **Potencia:** Excelente soporte para automatización de servidores, manipulación de archivos de texto (grep, awk, sed) y despliegues en entornos de la nube.

### **_c) PowerShell_**

* **Origen:** Creado por Microsoft para la administración avanzada de sistemas Windows, actualmente es de código abierto y multiplataforma (disponible en Linux y macOS).

* **Enfoque:** Orientado a objetos. A diferencia de Bash o cmd, la información no viaja como texto plano, sino como objetos estructurados con propiedades y métodos.

* **Sintaxis:** Utiliza verbos y sustantivos estandarizados llamados Cmdlets (ej. Get-Process, Set-Content).

* **Potencia:** Extremadamente robusto para la administración corporativa de servidores, integración con la nube (Azure/AWS) y automatización compleja mediante scripts .ps1.

***

## 4) Variables de entorno

Las variables de entorno son valores dinámicos globales que el sistema operativo y las aplicaciones utilizan para conocer la configuración del entorno de ejecución. Actúan como un almacenamiento de clave-valor accesible por cualquier proceso.

*  Propósito: Evitan tener que escribir rutas de acceso o configuraciones fijas (hardcoding) dentro de los programas.

* Ejemplos Comunes:
1. PATH: Lista de directorios donde el S.O. busca los archivos ejecutables cuando escribes un comando en la consola.

2. USER / USERNAME: El nombre del usuario que inició la sesión actual.

3. HOME / USERPROFILE: La ruta del directorio personal del usuario actual.

4. TEMP / TMP: Ubicación de los archivos temporales del sistema.

Manipulación en diferentes interfaces:

| Acción | CMD (Windows) | Bash (Linux/macOS) | PowerShell |
| :--- | :--- | :--- | :--- |
| **Mostrar $PATH** | `echo %PATH%` | `echo $PATH` | `echo $env:PATH` |
| **Crear/Modificar Variable** | `set MI_VAR=valor` | `export MI_VAR="valor"` | `$env:MI_VAR="valor"` |
