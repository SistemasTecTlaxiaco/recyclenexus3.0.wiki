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
 
Ilustración 1 Instalación de Vite
Creamos un archivo vite.config.js en la raíz del proyecto de guest book examples:
 
Ilustración 2 Archivo vite.config.js


Configuramos el servidor para redirigir a nuestro archivo de login.html que es el que nos redirigirá a los demás archivos de la interfaz de nuestro proyecto.
Es por ello que para que http-server abriera automáticamente login.html cuando accedamos al directorio raíz, creamos un archivo index.html que redirija automáticamente a login.html.
 
Ilustración 3 Archivo index.html
En nuestro caso, presentábamos problemas al querer abrir la interfaz de nuestro proyecto en el navegador http-server, ya que nos mostraba el listado de archivos en lugar de abrir directamente la página web de login.html, solucionamos esto utilizando Express.js para tener un mayor control sobre las rutas, es por eso que ejecutamos el comando de “npm install express” y posteriormente creamos un archivo server.js en la raíz del proyecto de guest book examples, por lo cual este archivo contendrá la configuración del servidor Express.
 
Ilustración 4 Archivo server.js
Es por ello que al ejecutar “node server.js” nos abriría el navegador donde nos mostraría la interfaz de nuestro proyecto.
 
Ilustración 5 Ejecucion de node server.js
O la otra opción que tendríamos era la de verificar el archivo de package.json para asegurarnos de que tiene un script de inicio configurado:
  
Ilustración 6 Archivo package.json
Nos aseguramos de haber tenido instaladas las dependencias necesarias (como Express) ejecutando “npm install” para posteriormente ejecutar el comando “npm start”, donde nos mostró en la consola de visual Studio Code que el servidor de localhost ya estaba funcionando en el puerto 5501 y así nos abriría la interfaz de nuestro proyecto en el navegador. 
 
Ilustración 7 Comando npm start




En esta primera parte nos abrió el login de nuestro proyecto donde tenemos dos botones, uno que es para crear una cuenta y la segunda para entrar ya teniendo una cuenta.
 
Ilustración 8 Login
Si seleccionamos la primera opción podemos darnos cuenta que nos envía a la página del tesnet donde el usuario debe de crear su cuenta de wallet.
 
Ilustración 9 Pagina de near para crear una cuenta de wallet
Por otro lado, si el usuario ya cuenta con una cuenta de wallet y seleccionaba la segunda opción de “empezar” lo enviaría a elegir un método de seguridad donde deberá seleccionar una opción.
 
Ilustración 10 Página para elegir un método de seguridad
Una vez hecho lo anterior pedirá que el usuario ingrese 8 dígitos de un código de verificación.
 
Ilustración 11 Código de verificación
Finalmente da la bienvenida a la interfaz del usuario donde en la parte superior hay una barra de menú con las opciones de Escaneo de código QR, puntos de concentración de reciclaje y tokens. En la parte central se visualizan dos opciones, una la de editar perfil y otra de compartir perfil.
 
Ilustración 12 Página de inicio
Si el usuario selecciona la opción de editar perfil, aparecerán distintos campos donde puede cambiar su nombre completo, nombre de usuario, sexo y agregar una pequeña descripción para finalmente guardar los cambios, cancelar o regresar a la página de inicio.
 
Ilustración 13 Pagina para editar perfil
En el caso de la opción de compartir perfil nos mostrará las distintas opciones de mensajería con las que contamos, por ejemplo si yo le doy en la opción de Gmail me enviará a la interfaz de Gmail.
 
Ilustración 14 Opción de compartir perfil
 
Ilustración 15 Correo

Regresando a la página de inicio, si yo me voy en la opción de escaneo de código QR me enviará a la siguiente interfaz.
 
Ilustración 16 Interfaz de código QR
Ahora, si yo me dirijo a la opción de puntos de concentración de reciclaje, me mostrará la interfaz donde se encuentra un mapa en el cual el usuario puede navegar para encontrar los puntos de concentración. Puede navegar en el mapa desde a nivel local como a nivel mundial.
 
Ilustración 17 Interfaz de puntos de concentración
Y por último tenemos la opción de la interfaz de la opción de tokens:
 
Ilustración 18 Interfaz de la wallet del proyecto
Para visualizar la cantidad de tokens que se obtienen al subir una imagen en la cuenta de wallet en NEAR, integramos a la página tokens.html con la blockchain de NEAR. Lo que implicó:
Conectar con la NEAR Wallet.
•	Interactuar con un contrato inteligente que maneje la lógica de subir imágenes y otorgar tokens.
•	Actualizar la interfaz de usuario para reflejar la cantidad de tokens obtenidos.
Para ello instalamos el SDK de NEAR para interactuar con la blockchain. Ejecutamos el comando “npm install near-api-js”
Luego, creamos un archivo JavaScript para manejar la configuración y las interacciones con NEAR. 
 
Ilustración 19 Archivo near-config.js














RESULTADOS.
Código página Login:
 
 
 
Código página seguridad:
 
 
 
Código página verificación:
 
 
 
Código página de inicio:
 
 
 
 
Código página editar perfil:
 
 
 
Código página de escaneo de QR:
 
 
 
Código página puntos de reciclaje:
 
 
Código página tokens:
 
 
 
 
 






CONCLUSIÓN
El desarrollo de esta aplicación descentralizada (dApp) en la plataforma NEAR Protocol ha sido una experiencia enriquecedora y didáctica, proporcionando una comprensión profunda tanto de los aspectos técnicos de la blockchain como de las mejores prácticas en el desarrollo de software moderno. 
La implementación de los contratos inteligentes fue una tarea central, permitiendo la creación de funcionalidades clave como el registro de usuarios, la carga y verificación de evidencias, y la asignación de tokens en función de la verificación realizada. Estos contratos, desplegados en la red de prueba de NEAR (Testnet), demostraron ser funcionales y seguros, cumpliendo con los requisitos establecidos.
La creación de la interfaz de usuario fue otro componente crucial del proyecto, diseñado para ser intuitivo y amigable. Utilizando HTML, CSS y JavaScript, se desarrollaron varias páginas web que permiten a los usuarios interactuar de manera fluida con los contratos inteligentes, facilitando operaciones como el inicio de sesión, la carga de evidencia y la visualización del balance de tokens. La integración de estas páginas con los contratos inteligentes fue exitosa, asegurando una comunicación eficiente y segura entre el front-end y el back-end.
La automatización del despliegue y la prueba continua a través de scripts de npm simplificó significativamente el flujo de trabajo, permitiendo un desarrollo iterativo y ágil. Los comandos automatizados, como “npm start”, facilitaron la iniciación rápida del servidor local y la verificación de las funcionalidades implementadas, mejorando la productividad y eficiencia del desarrollo.



