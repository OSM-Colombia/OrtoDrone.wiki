# Instalación de OpenDroneMap

El software que necesitas instalar es [OpenDroneMap - WebODM](https://github.com/OpenDroneMap/WebODM/). Los pasos de instalación en esa página suponen que tienes un Linux en tu computador. Si no tienes Linux en tu computador, aquí te explicamos cómo tenerlo en una máquina virtual dentro de Windows.

La instalación implica el uso de Docker, un mecanismo de contenerización, que realiza la gestión de todo el programa ODM.

Cuando la instalación esté terminada, puedes acceder a ODM por medio del navegador de Internet, y te conectas localmente a la interfaz OpenDroneMap.

## Linux

Si tienes un Linux con interfaz gráfica, abre la aplicación terminal, una aplicación que tiene un fondo normalmente negro, y puedes escribir comandos. Si está sin interfaz gráfica, entra a una sesión con el usuario y contraseña.

<img width="315" alt="image" src="https://github.com/user-attachments/assets/8df35cc6-e243-4a01-85d1-3a2918f0fc7d">

En ambos casos tendrás una consola donde puedes digitar comandos.

Primero, tienes que instalar los programas necesarios para que funcione:

```
sudo su -
apt install -y git docker-compose pip
apt install -y python3
ln -s /usr/bin/python3 /usr/bin/python
```

Una vez instalados los programas necesarios, puedes ejecutar OpenDroneMap:

```
git clone https://github.com/OpenDroneMap/WebODM --config core.autocrlf=input --depth 1
cd WebODM
./webodm.sh start
```

Si lo anterior funciona bien, podrás cargar un navegador de Integer y digitar: [http://localhost:8000](http://localhost:8000). Esto te cargará una interfaz como la siguiente:

![imagen](https://github.com/user-attachments/assets/6f44291a-1a26-4848-b813-fe1b03ebbac7)


## Windows con Linux virtualizado

Si no tienes un computador con Linux, puedes crear una [máquina virtual con VirtualBox](https://www.virtualbox.org/) y una vez creada puedes instalar alguna distribución de Linux, por ejemplo [Ubuntu](https://ubuntu.com/download/desktop). Si este proceso te parece complejo, puedes asistir a las charlas que damos para configurar el entorno.

Para instalar Linux en VirtualBox necesitas:

* 30 GB libres en el disco duro.
* Tener habilitado el mecanismo de virtualización en la BIOS.
* Permisos de administración para instalar aplicaciones en Windows.

Lo primero que tienes que hacer es descargar la [aplicación VirtualBox](https://www.virtualbox.org/wiki/Downloads). En este caso descarga el archivo de Windows Hosts.

<img width="937" alt="image" src="https://github.com/user-attachments/assets/f3412b7e-ac6b-413e-8250-844d41e6a99f">

Abres el instalador y sigues el proceso de instalación. Este proceso requiere permisos de administrador.

Ahora, vamos a descargar una distribución de Linux. En este ejemplo vamos a descargar Ubuntu Server. Escoger una distribución de Linux es como escoger un sabor de helado, a cada persona le gusta uno diferente. En este ejemplo escogimos Ubuntu Server porque "Ubuntu" tiene mucho soporte de una gran comunidad, y "server" para que no tenga interfaz gráfica, lo cual reduce posibles errores durante el proceso.

Lo puedes descargar de la [página de Ubuntu Server](https://ubuntu.com/download/server) y te descargará un archivo con extensión .iso.

<img width="1105" alt="image" src="https://github.com/user-attachments/assets/e630b6ad-a313-4dfb-bba6-69d5f693b2b2">

Una vez instalado VirtualBox y descargada la imagen de Linux, puedes comenzar con la creación de la máquina virtual. Abre VirtualBox haciendo doble click en este ícono:

<img width="97" alt="image" src="https://github.com/user-attachments/assets/620137d6-0155-4724-a19d-38236643a681">

En la pantalla principal de VirtualBox, haces click en Nuevo (New) para crear una máquina virtual.

<img width="720" alt="image" src="https://github.com/user-attachments/assets/5a19a2ff-a093-4d77-97b2-98bdb22809dd">

Como nombre, le puedes dar: OpenDroneMap. En la parte de ISO image, busca el archivo de Linux Ubuntu Server que descargaste, que debe estar en el directorio Descargas.

<img width="954" alt="image" src="https://github.com/user-attachments/assets/d5bfe3a2-b01e-419d-99be-2378a6f4c8b2">

VirtualBox detecta que estás instalando un Ubuntu, por lo que te ofrece configurar algunas cosas desde ya. Si estás instalando otra distribución, este paso no aparece.

Indicas un nombre de usuario, una contraseña y activa la opción de instalar los **Guest additions**.

<img width="955" alt="image" src="https://github.com/user-attachments/assets/98512fa7-2e8e-4929-874f-ae510dfe4e10">

Dependiendo de las características de tu computador, puedes crear una máquina virtual grande o pequeña. Te recomendamos ser prudente, ya que recursos de tu computador físico (CPU y memoria RAM) serán usados exclusivamente por la máquina virtual. Por eso hay que se conservadores si es la primera vez que usas virtualización.

En este ejemplo, el computador físico tiene 16 GB de RAM y 8 CPUs. Para la máquina virtual asignamos el 25% de esos recursos: 3 CPUs y 4 GB de RAM.

Si durante el procesamiento de imágenes percibes que tu computador tiene aún recursos disponibles, entonces puedes aumentar estos recursos en la máquina virtual.

<img width="955" alt="image" src="https://github.com/user-attachments/assets/0f246d98-f718-4b22-af32-060b89baf751">

Ahora le vas a asignar un disco duro virtual a la máquina virtual, lo que se traduce en que va a crear un archivo muy grande en tu disco duro real. En este caso le vamos a asignar 30 GB de disco duro virtual.

Ya has terminado de indicar las caracaterísticas de tu máquina virtual. Ahoa se procede a la creación e instalación de Linux.

<img width="953" alt="image" src="https://github.com/user-attachments/assets/9ef8741b-9d8a-4524-816d-052eab63a485">

Cuando le das crear, cargará una ventana en tu computador, y se ve cómo inicia el instalador. Puede que te aparezcan algunos mensajes de captura de teclado y mouse, los cuales puedes ignorar.

Después te aparecen algunas preguntar del instalador, como el idioma, la distribución del teclado

Idioma de la instalación. Te recomendamos español para que sea más fácil tu inicio con Linux.

<img width="642" alt="image" src="https://github.com/user-attachments/assets/1243802f-0fd9-40df-854c-1063a6ff82bb">

Distribución del teclado. Escoger español para que los símbolos se ajusten.

<img width="639" alt="image" src="https://github.com/user-attachments/assets/0e279314-c0b4-487f-bcf0-666cdbe204e8">

Tipo de Ubuntu a instalar. Ubuntu Server es lo que necesitadmos.

<img width="636" alt="image" src="https://github.com/user-attachments/assets/413877f1-d454-4aac-ab21-25331517703e">

Configuración de red. Dejar la que nos propone, ya que es una interfaz de red virtualizada.

<img width="637" alt="image" src="https://github.com/user-attachments/assets/14205b1b-2924-4273-993f-8e78db280237">

Configuración Proxy. Dejar como está.

<img width="638" alt="image" src="https://github.com/user-attachments/assets/dacc63cf-8d91-4689-a818-be648a453b62">

Después procede a preparar unos elementos de la instalación.

<img width="638" alt="image" src="https://github.com/user-attachments/assets/76f9fc86-91df-4fe5-bc40-a62b47d19bb5">

Ahora configura el particionamiento del disco virtual.

<img width="640" alt="image" src="https://github.com/user-attachments/assets/69cdd66b-dabd-4230-80fe-c9785fbec3ac">

Te muestra como va a dejar el disco. Lo dejas así por ser un disco virtual.

<img width="638" alt="image" src="https://github.com/user-attachments/assets/e775e240-1a67-42c4-9eb5-64a126866429">

Le das continuar.

<img width="320" alt="image" src="https://github.com/user-attachments/assets/7f298fd9-425d-4821-9151-9d9ab06204a8">

Ahora las credenciales y el nombre del equipo.

<img width="639" alt="image" src="https://github.com/user-attachments/assets/4eba8bed-32a6-4b8a-9d1e-4a9e4e3f19ba">

Saltar la opción de Ubuntu pro.

<img width="638" alt="image" src="https://github.com/user-attachments/assets/4b465b5c-e150-48db-be44-6f5f73992a1b">

Ignoramos la opción de SSH.

<img width="638" alt="image" src="https://github.com/user-attachments/assets/9ff254cd-2109-4ced-b806-d4d6910e5443">

Dejamos la lista de paquetes que ofrece.

<img width="636" alt="image" src="https://github.com/user-attachments/assets/6814dafa-9f90-4874-b1cc-95a573c0176d">

Realiza la instalación.

<img width="636" alt="image" src="https://github.com/user-attachments/assets/a3d6fe6a-2f18-4c79-b374-9c0324cf990d">

Al final, te aparece la opción de reiniciar la máquina virtual.

<img width="215" alt="image" src="https://github.com/user-attachments/assets/15d9f93c-a543-4c08-bfd9-135bef6f5c1c">

Después de reiniciar, te aparecerá una pantalla negra así.

<img width="188" alt="image" src="https://github.com/user-attachments/assets/3ee46f64-0dbb-46b0-8330-bc0465826eae">

Ahí digitas el usuario y contraseña, y habrás iniciado sesión en Linux.

En este punto ya tienes un Linux (virtualizado) en tu computador, entonces puedes proceder el paso de instalación de OpenDroneMap el Linux.



