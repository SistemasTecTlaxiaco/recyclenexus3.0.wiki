![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/34fea134-1b7f-494a-960e-4275add5b481)

INTRODUCCIÓN
En el desarrollo de aplicaciones descentralizadas (dApps) sobre la blockchain de NEAR Protocol, la integración de contratos inteligentes y la creación de interfaces de usuario amigables son aspectos fundamentales para ofrecer una experiencia completa y eficiente. Este proyecto de práctica se centra en la implementación de un sistema que permite a los usuarios registrar y gestionar sus evidencias mediante el uso de contratos inteligentes desplegados en la red de prueba de NEAR (Testnet). La finalidad principal de este sistema es proporcionar una plataforma que registre la evidencia de los usuarios, verifique dicha evidencia y recompense con tokens basados en la blockchain de NEAR.
El proceso comenzó con la configuración del entorno de desarrollo, incluyendo la instalación y configuración de herramientas esenciales como Mocha y Chai para realizar pruebas unitarias. Estos módulos de Node.js nos permitieron garantizar la funcionalidad correcta de los contratos inteligentes antes de su despliegue. Posteriormente, se crearon varias páginas web utilizando HTML, CSS y JavaScript para proporcionar una interfaz gráfica que interactúe con los contratos inteligentes. Entre las páginas desarrolladas se encuentran una página de inicio de sesión, una página para cargar evidencia, y una página para visualizar el balance de tokens.
El despliegue del contrato inteligente se gestionó a través de scripts automatizados utilizando npm, lo que facilitó el proceso de desarrollo y pruebas. Se utilizaron comandos como “npm start” para lanzar el servidor local y abrir automáticamente las páginas web en el navegador, permitiendo una rápida verificación de las funcionalidades implementadas. La integración de estos componentes y la correcta configuración del entorno de desarrollo garantizan un flujo de trabajo eficiente y coherente, alineado con las mejores prácticas del desarrollo de software moderno.


OBJETIVO
Desarrollar una aplicación descentralizada (dApp) sobre la blockchain de NEAR Protocol que permita a los usuarios registrar y gestionar evidencias digitales, verificarlas y obtener recompensas en forma de tokens.
Desarrollo de Contratos Inteligentes:
•	Implementar contratos inteligentes que permitan el registro de usuarios, la carga de evidencias, la verificación de dichas evidencias y la asignación de tokens en función de la verificación realizada.
•	Desplegar los contratos inteligentes en la red de prueba de NEAR (Testnet) y realizar pruebas exhaustivas para asegurar su correcto funcionamiento.
Creación de la Interfaz de Usuario:
•	Diseñar y desarrollar páginas web intuitivas y amigables utilizando HTML, CSS y JavaScript, que permitan a los usuarios interactuar con los contratos inteligentes, Así como implementar funcionalidades clave en las páginas web, como el inicio de sesión, la carga de evidencia, la visualización del balance de tokens y la realización de transacciones.
Integración y Automatización:
•	Integrar la interfaz de usuario con los contratos inteligentes desplegados, asegurando una comunicación fluida y segura entre el front-end y el back-end.
•	Configurar scripts automatizados utilizando npm para facilitar el despliegue y la prueba continua de la aplicación, permitiendo el uso de comandos simplificados como “npm start” para iniciar el servidor local y abrir automáticamente las páginas web en el navegador.


MATERIALES
•	Internet
•	Word
•	Visual Studio Code
•	Ubuntu
•	WSL
















Lo que se realizó primero fue una configuración del Servidor de Desarrollo. Para ello instalamos vite utilizando el siguiente comando:
 

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/1d1744d3-cfa7-48f0-9f6b-a06b82f3d298)


Ilustración 1 Instalación de Vite
Creamos un archivo vite.config.js en la raíz del proyecto de guest book examples:


Configuramos el servidor para redirigir a nuestro archivo de login.html que es el que nos redirigirá a los demás archivos de la interfaz de nuestro proyecto.
Es por ello que para que http-server abriera automáticamente login.html cuando accedamos al directorio raíz, creamos un archivo index.html que redirija automáticamente a login.html.


![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/cf131ad4-8eb8-4ca1-a104-73241df8d12f)


Ilustración 3 Archivo index.html
En nuestro caso, presentábamos problemas al querer abrir la interfaz de nuestro proyecto en el navegador http-server, ya que nos mostraba el listado de archivos en lugar de abrir directamente la página web de login.html, solucionamos esto utilizando Express.js para tener un mayor control sobre las rutas, es por eso que ejecutamos el comando de “npm install express” y posteriormente creamos un archivo server.js en la raíz del proyecto de guest book examples, por lo cual este archivo contendrá la configuración del servidor Express.
 

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/9449a1b4-e9a5-4688-ae7c-4e6233dddb41)

Ilustración 4 Archivo server.js
Es por ello que al ejecutar “node server.js” nos abriría el navegador donde nos mostraría la interfaz de nuestro proyecto.

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/5a48c480-628c-4f5b-9f0e-9dee8259f1a3)

 
Ilustración 5 Ejecucion de node server.js
O la otra opción que tendríamos era la de verificar el archivo de package.json para asegurarnos de que tiene un script de inicio configurado:

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/8a530987-61be-43ad-8d94-879f11878466)

  
Ilustración 6 Archivo package.json
Nos aseguramos de haber tenido instaladas las dependencias necesarias (como Express) ejecutando “npm install” para posteriormente ejecutar el comando “npm start”, donde nos mostró en la consola de visual Studio Code que el servidor de localhost ya estaba funcionando en el puerto 5501 y así nos abriría la interfaz de nuestro proyecto en el navegador. 
 
![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/2081a09f-a48b-49d4-a45f-18453231d82f)

Ilustración 7 Comando npm start




En esta primera parte nos abrió el login de nuestro proyecto donde tenemos dos botones, uno que es para crear una cuenta y la segunda para entrar ya teniendo una cuenta.
 

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/c5911c1a-cf53-4ee7-bf06-5065501e27ed)

Ilustración 8 Login
Si seleccionamos la primera opción podemos darnos cuenta que nos envía a la página del tesnet donde el usuario debe de crear su cuenta de wallet.

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/1dfce479-0015-4915-ae12-b5fd0ae5c12a)

 
Ilustración 9 Pagina de near para crear una cuenta de wallet
Por otro lado, si el usuario ya cuenta con una cuenta de wallet y seleccionaba la segunda opción de “empezar” lo enviaría a elegir un método de seguridad donde deberá seleccionar una opción.
 
![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/fef187c1-ab89-4f2b-9d59-e1c946bf2666)

Ilustración 10 Página para elegir un método de seguridad
Una vez hecho lo anterior pedirá que el usuario ingrese 8 dígitos de un código de verificación.

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/e044d238-2033-426a-9bfc-0bf598e8e5db)

 
Ilustración 11 Código de verificación
Finalmente da la bienvenida a la interfaz del usuario donde en la parte superior hay una barra de menú con las opciones de Escaneo de código QR, puntos de concentración de reciclaje y tokens. En la parte central se visualizan dos opciones, una la de editar perfil y otra de compartir perfil.

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/6eaabe17-b99e-4487-96d8-30e7e29bd772)

 
Ilustración 12 Página de inicio
Si el usuario selecciona la opción de editar perfil, aparecerán distintos campos donde puede cambiar su nombre completo, nombre de usuario, sexo y agregar una pequeña descripción para finalmente guardar los cambios, cancelar o regresar a la página de inicio.

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/779f31a5-f65b-49a5-9767-6659f3dc4355)

 
Ilustración 13 Pagina para editar perfil
En el caso de la opción de compartir perfil nos mostrará las distintas opciones de mensajería con las que contamos, por ejemplo si yo le doy en la opción de Gmail me enviará a la interfaz de Gmail.

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/871e3659-0ba6-4d63-904f-bcc12441916e)

 
Ilustración 14 Opción de compartir perfil

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/ca54bdc1-c73b-493f-a438-93a2de9fcee1)

 
Ilustración 15 Correo

Regresando a la página de inicio, si yo me voy en la opción de escaneo de código QR me enviará a la siguiente interfaz.

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/e89f2442-c16a-48ed-a0ab-ade05b57ae0d)

 
Ilustración 16 Interfaz de código QR
Ahora, si yo me dirijo a la opción de puntos de concentración de reciclaje, me mostrará la interfaz donde se encuentra un mapa en el cual el usuario puede navegar para encontrar los puntos de concentración. Puede navegar en el mapa desde a nivel local como a nivel mundial.
 
Ilustración 17 Interfaz de puntos de concentración
Y por último tenemos la opción de la interfaz de la opción de tokens:

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/b025ca68-26a8-4ecc-9dd5-cf951b69ae38)

 
Ilustración 18 Interfaz de la wallet del proyecto
Para visualizar la cantidad de tokens que se obtienen al subir una imagen en la cuenta de wallet en NEAR, integramos a la página tokens.html con la blockchain de NEAR. Lo que implicó:
Conectar con la NEAR Wallet.
•	Interactuar con un contrato inteligente que maneje la lógica de subir imágenes y otorgar tokens.
•	Actualizar la interfaz de usuario para reflejar la cantidad de tokens obtenidos.
Para ello instalamos el SDK de NEAR para interactuar con la blockchain. Ejecutamos el comando “npm install near-api-js”
Luego, creamos un archivo JavaScript para manejar la configuración y las interacciones con NEAR. 
 
![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/492ab83d-39bf-48f1-b072-602276a4ab55)

Ilustración 19 Archivo near-config.js














RESULTADOS.
Código página Login:
 
 
![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/6ef82bd5-e147-4a5b-ac8f-96ad1a9f7071)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/f7347886-4c07-4e02-b820-14daf43ab589)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/aaf53e00-f61f-4d6f-80ad-efca9e52375f)


 
Código página seguridad:
 
 
![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/567e9686-d8a1-47cc-bfce-d9b6b86048ef)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/6042f0de-1c16-407b-b68f-e01d5dc97412)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/93c82428-0c9d-4daa-a3b6-0d8533f1fdda)


Código página verificación:
 
 
![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/3c214a66-9117-4de7-a1e5-0264ec1b766f)


![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/385abd35-b153-4a1d-a332-8c2792be0189)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/56603e0f-6855-4ee0-93f5-de1ec177d6b6)


 
Código página de inicio:
 
 
![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/1fd07609-4fa0-4e49-acec-fae890c9f70e)


 
![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/cef2890b-7c12-415c-bc7e-a6fb3cdc833c)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/4c84aae9-4277-43d1-b7c9-29ddd513e430)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/0b20bf18-44cc-4490-b748-720a0bfbd977)


Código página editar perfil:
 
 
![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/b03acfb4-2b2b-431f-a37e-d00e63438292)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/a3796a62-d01c-4ae6-9b29-8ba93b5fbca5)

 
![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/b369396a-da42-4b2f-82a0-feed81b37f2e)


Código página de escaneo de QR:
 
 
![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/36790130-511a-4a31-9559-f1015c8a62c3)


![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/707893a7-44c2-42ee-bae7-90aa60591285)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/59d96f9c-d83e-433f-bbfc-3fd60922af3f)


Código página puntos de reciclaje:
 
 
![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/715d5c0a-737f-46b8-9475-3d325f9d2161)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/ed4072cc-2c89-40c8-945e-124af53cb3f8)



Código página tokens:

 
![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/a927aafa-4b98-44af-b313-f20f82ec54a4)

 
 
![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/f3ad2828-2454-42b9-8500-7836cfb3338f)

 
![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/8efa4fd9-cb4a-4c98-b3a4-5c1f9f811b40)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/ba40530b-c9a3-416c-896c-eac01f6e2417)


![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/740b7ca2-e450-4bdc-8db3-cdb8258cd82f)



CONCLUSIÓN
El desarrollo de esta aplicación descentralizada (dApp) en la plataforma NEAR Protocol ha sido una experiencia enriquecedora y didáctica, proporcionando una comprensión profunda tanto de los aspectos técnicos de la blockchain como de las mejores prácticas en el desarrollo de software moderno. 
La implementación de los contratos inteligentes fue una tarea central, permitiendo la creación de funcionalidades clave como el registro de usuarios, la carga y verificación de evidencias, y la asignación de tokens en función de la verificación realizada. Estos contratos, desplegados en la red de prueba de NEAR (Testnet), demostraron ser funcionales y seguros, cumpliendo con los requisitos establecidos.
La creación de la interfaz de usuario fue otro componente crucial del proyecto, diseñado para ser intuitivo y amigable. Utilizando HTML, CSS y JavaScript, se desarrollaron varias páginas web que permiten a los usuarios interactuar de manera fluida con los contratos inteligentes, facilitando operaciones como el inicio de sesión, la carga de evidencia y la visualización del balance de tokens. La integración de estas páginas con los contratos inteligentes fue exitosa, asegurando una comunicación eficiente y segura entre el front-end y el back-end.
La automatización del despliegue y la prueba continua a través de scripts de npm simplificó significativamente el flujo de trabajo, permitiendo un desarrollo iterativo y ágil. Los comandos automatizados, como “npm start”, facilitaron la iniciación rápida del servidor local y la verificación de las funcionalidades implementadas, mejorando la productividad y eficiencia del desarrollo.



