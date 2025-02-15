![image](https://github.com/jimalvarezm/Practica4_01SO01/blob/main/ucuencatec-tecazuay_logos.jpg?raw=true)

# Práctica 4: Características de los procesos - Monitorización de Procesos en Linux

**Integrantes:**<br/>
* Yadira Nataly Merchan Cedillo
* Jimmy Antonio Alvarez Molina

**Resumen**<br/>
Este informe documenta el proceso de instalación y configuración de Windows 10 y Ubuntu en un entorno de máquina virtual utilizando la técnica de Dual Boot. La práctica se centra en la monitorización de procesos en Linux, permitiendo a los estudiantes explorar las características fundamentales de ambos sistemas operativos en un entorno controlado. Se incluye una revisión del proceso de personalización del gestor de arranque GRUB, que no solo mejora la experiencia del usuario, sino que también facilita la selección del sistema operativo al inicio. Este documento tiene como objetivo proporcionar una guía exhaustiva para la instalación de sistemas operativos en máquinas virtuales, destacando la importancia de la virtualización en la educación y el desarrollo de habilidades técnicas.

**Abstract**<br/>
This report documents the process of installing and configuring Windows 10 and Ubuntu in a virtual machine environment using the Dual Boot technique. The focus of this practice is on monitoring processes in Linux, allowing students to explore the fundamental features of both operating systems within a controlled setting. It includes a review of the customization of the GRUB bootloader, which not only enhances user experience but also facilitates the selection of the desired operating system during startup. The aim of this document is to provide a comprehensive guide for the installation of operating systems on virtual machines, emphasizing the importance of virtualization in education and the development of technical skills.

***

# Introducción
En el contexto de los sistemas operativos, un proceso se define como una instancia activa de un programa en ejecución. Los procesos son esenciales para la gestión de la ejecución de aplicaciones, ya que utilizan recursos del sistema, como la CPU, la memoria y el almacenamiento. Cada proceso opera en un espacio de memoria independiente, lo que le permite ejecutar instrucciones de manera aislada. Esta característica es fundamental para que múltiples programas puedan funcionar simultáneamente sin interferencias, garantizando así un entorno operativo eficiente. La planificación de procesos es un mecanismo crítico mediante el cual el sistema operativo determina qué procesos deben ejecutarse y en qué secuencia. Para lograr esto, se emplean diversos algoritmos de planificación que asignan tiempo de CPU a los procesos basándose en diferentes criterios, tales como la prioridad del proceso y el tiempo de espera.

El arranque del sistema, conocido como `proceso de boot`, es el procedimiento inicial que carga el sistema operativo en la memoria al encender el ordenador. Este proceso comienza con la activación del hardware, seguido de la ejecución del BIOS o UEFI, que realiza una serie de pruebas diagnósticas y da inicio al arranque del sistema operativo. Posteriormente, el sistema operativo inicia su núcleo y activa los procesos necesarios para su funcionamiento.

Durante la fase de arranque, el sistema operativo gestiona la asignación de recursos esenciales para la inicialización y ejecución de procesos. Esto incluye la configuración de la memoria, la inicialización de dispositivos de hardware y la carga de servicios del sistema, asegurando que el entorno esté completamente preparado para la operación efectiva de las aplicaciones.

## Objetivo General
El objetivo principal de esta práctica es capacitar a los estudiantes en la comprensión profunda de la gestión de procesos dentro de un sistema operativo. Esto incluye el estudio detallado de las fases de creación, ejecución y finalización de los procesos, así como la implementación y optimización de técnicas de planificación que mejoren el rendimiento general del sistema. A través de esta experiencia práctica, se busca que los estudiantes desarrollen habilidades críticas en la administración eficiente de recursos del sistema.

## Objetivos Específicos
* Permitir que nosotros los estudiantes podamos entender las diferentes etapas del ciclo de vida de un proceso, desde su creación hasta su finalización, incluyendo la asignación de recursos y la gestión de estados.

* Entendemiento para implementar y optimizar algoritmos de planificación de procesos, con énfasis en cómo estos algoritmos pueden mejorar el rendimiento del sistema mediante la asignación eficiente del tiempo de CPU.

* Gestionar procesos a través de herramientas de monitoreo, permitiéndoles cambiar prioridades y realizar ajustes tanto al momento de la creación como durante la ejecución de los mismos.

* Facilitar la comprensión del proceso de arranque del sistema operativo, abarcando desde la inicialización del hardware hasta la carga y configuración del sistema operativo. Esto asegurará una puesta en marcha efectiva y una adecuada administración de los recursos disponibles.

* Desarrollar habilidades en la identificación y resolución de problemas relacionados con la gestión de procesos, preparando a los estudiantes para enfrentar desafíos en entornos de producción.

***

# Desarrollo

## Sección 1: Script o comando para monitorizar el uso de recursos por un proceso.

### 1. Creación del Script:

Se realiza un script para monitorear los procesos de la computadora. Este script pedirá un PID como primer paso, después verificara si el PID proporcionado es correcto y de ser así mostrara la hora en la que empezó a monitorear el proceso y mostrara en pantalla los recursos que está consumiendo en ese momento, en este caso los recursos que mostrara son el CPU y la memoria. Posteriormente el script estaría monitoreando cada minuto los recursos que está consumiendo el proceso activo. Ahora de ser el caso de que el PID proporcionado no está activo o no es correcto el usuario observara un mensaje de que el PID está inactivo por lo cual se usó la salida de exit 1 que indica cuando el script finalizó con errores. De ser necesario se puede cambiar cada cuando tiempo quiere que indique la salida de los procesos monitoreados.

* 1.1. Creamos un archivo .sh para el script donde escribiremos los comandos y líneas de códigos. En este caso, le ponemos por nombre `process-monitoring.sh`. 

```bash 
process-monitoring.sh
``` 
![image](https://github.com/user-attachments/assets/79002188-81e0-43cf-8b27-82e3e9f90c0e)

* 1.2. Luego de haber creado el script `.sh`, con el comando: `sudo nano process-monitoring.sh`, para luego empezar a escribir las líneas de código y comando para el script.

![Screenshot 2025-02-15 111938](https://github.com/user-attachments/assets/3960bf3c-6fd9-4be7-91e0-603d6e0c34fc)

* 1.3. Le damos permiso de ejecución al script.
```bash 
sudo chmod +x process-monitoring.sh
``` 
![image](https://github.com/user-attachments/assets/2d715c89-662d-4720-b252-d789735de9b4)

* 1.4. Ejecutamos el script con el siguiente comando:
```bash 
sudo ./process-monitoring.sh
``` 
![image](https://github.com/user-attachments/assets/20ea9603-989c-4c39-9c2b-c6ca14911722)

Como se puede ver, el script opera correctamente y notifica al usuario cada minuto sobre los recursos que está utilizando el proceso seleccionado para la ejecución del script. Si el usuario desea dejar de monitorear, puede interrumpirlo utilizando la combinación de teclas `Ctrl+C`.


### 2. Cambiar la prioridad de los procesos con `nice`.

Para ejecutar una aplicación con la prioridad deseada, utilizaremos el comando `nice`. Por ejemplo, si deseamos iniciar el navegador Firefox con una prioridad más alta, podemos emplear el siguiente comando: `nice -n -5 firefox &`. Es importante señalar que el símbolo `&` se utiliza al final del comando para liberar la terminal y permitir que siga operando.

* 2.1. Ejecutamos el siguiente comnado para iniciar Firefox con una prioridad más alta:
```bash 
nice -n -5 firefox &
``` 
![Screenshot 2025-02-15 113758](https://github.com/user-attachments/assets/3bbee4e0-3599-4d9e-8c91-d43561505542)

![Screenshot 2025-02-15 114046](https://github.com/user-attachments/assets/48f4f86c-1a5e-4164-a952-0dd068f81336)

* 2.2. Ejecutamos `htop` para ver que la orden de prioridad ha cambiado efectivamente.

![Screenshot 2025-02-15 114128](https://github.com/user-attachments/assets/84bff1b5-b82a-4886-bf93-a8939894e65d)


### 3. Cambiar la prioridad de los procesos
El uso del comando renice es bastante similar pero varia en algo mientras que para usar `nice`es para abrir el proceso, `renice` en cambio es utilizado para cambiar el orden de prioridad de un proceso ya activo. En este caso se utiliza de la siguiente forma:

*3.1. Ejecutamos el siguiente comando para ver que si funcionó el cambio que se utilizó con el comando `htop`:

```bash 
sudo renice -10 3721
``` 
![Screenshot 2025-02-15 114908](https://github.com/user-attachments/assets/f173a09c-66a9-4dd6-90ad-47736e5f3025)

***


## Sección 2:  Descarga y configuración de la máquinas virtuales para el Dual Boot

### 1. Instalación de Windows:

**1.1. Se descargó la imagen ISO de Windows 10 desde el sitio oficial de Microsoft.**
![image](https://github.com/user-attachments/assets/c93dcc4a-eb1a-47c5-8524-8554b3126d6c)
![image](https://github.com/user-attachments/assets/46801c53-690c-4477-ae3c-e28694991b9f)

**1.2. En VirtualBox, se creó una nueva máquina virtual con el nombre Windows 10.**
![image](https://github.com/user-attachments/assets/913c5bfe-4fa6-47f7-a04d-d136d921523d)

**1.3. Se configuraron los parámetros de hardware (RAM, procesador, almacenamiento).**
![image](https://github.com/user-attachments/assets/74d01a85-0d1c-4989-98af-6e525535cab9)

**1.4. Instalación de Windows.**
![image](https://github.com/user-attachments/assets/65fd7638-a618-4220-9345-c15fbd73167f)
![image](https://github.com/user-attachments/assets/9a92ee4d-9eb0-47aa-a826-4fdc91ca6ced)

* Elegimos la versión de Windows 10 a instalar (Windows 10 Pro).
![image](https://github.com/user-attachments/assets/64e12131-a0e2-4982-a482-d4619be4de23)

* Luego, creamos la partición de disco para Windows y se inició la instalación.
![image](https://github.com/user-attachments/assets/fcf14a31-e4c6-4266-b5a0-6103e9ea72eb)
![image](https://github.com/user-attachments/assets/8dc9655c-41c9-45a1-a8f4-3f0561f0bccd)
![image](https://github.com/user-attachments/assets/80f4cb73-a59d-4808-8961-b20d1c28d902)
![image](https://github.com/user-attachments/assets/18537efa-e907-4135-9666-07d67d8a0397)

### 2. Instalación de Ubuntu:

* 2.1 Luego de haber creado la máquina virtual nueva con el ISO de la distribución de Ubuntu que usamos, haber otorgado los recursos de hardware necesarios, iniciamos la VM, para la instalación del sistema operativo.   
![image](https://github.com/user-attachments/assets/8f1cd851-64eb-40db-b83b-6fdd1811da4f)
![image](https://github.com/user-attachments/assets/90c4c122-8851-4966-9249-07a30ccc2ffd)

* 2.2. Configuramos las particiones manualmente, asignando espacio al sistema raíz `/`, `swap` y `home`.
![image](https://github.com/user-attachments/assets/db3d4bf9-d7fb-4ad3-99bf-b6aa2d7ecff1)

* 2.3. Creamos la cuenta de usuario a usar dentro del sistema y completar la instalación.
![image](https://github.com/user-attachments/assets/9222ca9f-0f0c-44b4-b227-a6d73011e701)

* 2.4. Una vez instalado Ubuntu, reiniciamos la VM y verificamos el funcionamiento del Dual Boot.
![image](https://github.com/user-attachments/assets/eb029dff-da3e-4209-ada1-e8df501bd78c)

### 3. Personalización del gestor de arranque GRUB

Para mejorar la presentación del menú de arranque, se personalizó `GRUB `con una imagen representativa de la Universidad de Cuenca.

* 3.1. Con el siguiente comando, actualizamos primero el sistema.
```bash
sudo apt update && sudo apt upgrade -y
```
![image](https://github.com/user-attachments/assets/ed807d68-16e3-4699-bc89-caa2b440e5fa)

* 3.2. Instalamos el GRUB Customizer.
 ```bash
sudo add-apt-repository ppa:danielrichter2007/grub-customizer
```

```bash 
sudo apt update
```

```bash 
sudo apt install grub-customizer -y
```
![image](https://github.com/user-attachments/assets/b1b7cde0-afce-463d-a436-39be90b4b5bb)

![image](https://github.com/user-attachments/assets/98017ecf-5d7b-4120-875c-f008b2de0e38)

![image](https://github.com/user-attachments/assets/232e0c81-f58d-484b-8907-3974ae9ef83e)

![image](https://github.com/user-attachments/assets/2f588ea5-7431-4945-8de9-f916676a8d03)

![image](https://github.com/user-attachments/assets/de208a7b-0a12-43b4-9e9d-91b4b9e58dd9)

* 3.3. Finalmente, configuramos el fondo de GRUB.

Ejecutandos el siguiente comando, para iniciar GRUB-Customizer:
```bash 
grub-customizer
```

* 3..4. Seleccionamos la opción de `modificar el fondo de GRUB`, para así cargar la imagen de la Universidad de Cuenca. Una vez hechos estos cambios, lo aplicamos  y reiniciamos la máquina para verificar la personalización. 

![image](https://github.com/user-attachments/assets/d470e98c-db0b-4add-91e8-9b4dcc2daf21)
![image](https://github.com/user-attachments/assets/cc6dbfe0-9436-438f-94a4-4e0214af6b90)







# Conclusiones
La realización de esta práctica ha permitido nos ha permitido adquirir un entendimiento integral sobre la gestión de procesos en sistemas operativos, destacando la importancia de cada etapa del ciclo de vida de un proceso, desde su creación hasta su finalización. A través de la implementación y optimización de algoritmos de planificación, de esta forma hemos podido observar cómo estas técnicas impactan directamente en el rendimiento del sistema, mejorando la eficiencia en el uso de recursos.

Asimismo, se ha enfatizado la relevancia del monitoreo de procesos, proporcionandonos las herramientas necesarias para gestionar prioridades y realizar ajustes en tiempo real. Esta experiencia práctica ha sido fundamental para consolidar nuestros conocimientos teóricos adquiridos en el aula, ofreciendo un entorno controlado donde podamos nosotros, como estudiantes en formación profesional, aplicar conceptos complejos de manera efectiva.

El análisis del proceso de arranque del sistema operativo ha sido otro aspecto crucial de esta práctica. Comprender la secuencia de inicialización del hardware y la carga del sistema operativo es esencial para garantizar una administración adecuada de los recursos y una puesta en marcha eficiente. Esta comprensión no solo es vital nuestro desarrollo académico, sino que también nos prepara para enfrentar desafíos en entornos profesionales.

# Recomendaciones
*Continuar explorando diferentes algoritmos de planificación, incluyendo sus ventajas y desventajas, para desarrollar una comprensión más robusta de cómo afectan el rendimiento del sistema.

* Implementar prácticas adicionales que incluyan herramientas de monitoreo avanzadas, permitiendonos analizar el comportamiento de los procesos en situaciones de carga elevada y optimizar la gestión de recursos.

* Para fortalecer la comprensión del proceso de arranque, se aconseja realizar simulaciones que nos permitan experimentar con diferentes configuraciones de hardware y sistemas operativos, observando cómo estas variables afectan la inicialización y el rendimiento.

* Promover el trabajo en equipo durante la realización de proyectos relacionados con la gestión de procesos puede enriquecer el aprendizaje, fomentando el intercambio de ideas y la resolución conjunta de problemas.

* Dada la rápida evolución de la tecnología, es esencial que nos mantengamos actualizados sobre las últimas tendencias y desarrollos en la gestión de sistemas operativos y virtualización, lo cual es crucial para nuestra formación profesional y académica.

# Referencias
* Microsoft, “Descarga de Windows 10 ISO.” Disponible en: [LINK](https://www.microsoft.com.)
* Canonical, “Ubuntu Installation Guide.” Disponible en: [LINK](https://ubuntu.com.)
* Oracle, “Creating and Configuring Virtual Machines in VirtualBox.” Disponible en: [LINK](https://www.virtualbox.org.)
* D. Richter, “GRUB Customizer Documentation,” 2025. Disponible en: [LINK](https://launchpad.net/grub-customizer).
* Linux para Todos, “Cómo personalizar GRUB con GRUB Customizer,” YouTube, 2025. Disponible en: [LINK](https://youtu.be/59--Y3FguVs).




















