![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/66d6f904-4a4f-4066-82c6-176b32a025db)

INTRODUCCIÓN 

En el mundo de la tecnología blockchain, los contratos inteligentes juegan un 
papel fundamental al permitir la automatización y ejecución de acuerdos sin 
necesidad de intermediarios. En esta práctica, exploraremos el proceso de lectura 
y escritura de un contrato inteligente utilizando herramientas modernas de 
desarrollo como Visual Studio Code (VS Code) ejecutado en un entorno Ubuntu 
con Windows Subsystem for Linux (WSL). Además, nos conectaremos a la testnet 
de Near, una plataforma blockchain que ofrece contratos inteligentes escalables y 
de alto rendimiento. 
El objetivo de esta práctica es familiarizarnos con el desarrollo de contratos 
inteligentes en un entorno de desarrollo integrado (IDE) popular como VS Code, 
aprovechando las ventajas de trabajar en un sistema operativo basado en Linux 
con la comodidad de WSL. Además, exploraremos cómo interactuar con la red de 
prueba de Near para desplegar y probar nuestros contratos inteligentes en un 
entorno simulado antes de su implementación en la red principal. 
En este reporte, describiremos los pasos necesarios para configurar nuestro 
entorno de desarrollo, comprenderemos los conceptos básicos de la escritura de 
contratos inteligentes y exploraremos las capacidades de Near para el desarrollo y 
despliegue de estos contratos en su testnet.

OBJETIVOS. 
Configuración del entorno de desarrollo: 
 Conexión de la cuenta de wallet con la testnet de NEAR Protocol: NEAR 
Protocol como una plataforma de contratos inteligentes y aplicaciones 
descentralizadas (dApps). 
 Descripción de cómo crear una cuenta de wallet en NEAR. 
 Detalles sobre cómo conectaste tu cuenta de wallet a la testnet de NEAR 
desde Visual Studio Code utilizando herramientas como NEAR CLI. 
 Desarrollo y despliegue del contrato inteligente: 
 Pasos para escribir el código del contrato inteligente utilizando un lenguaje 
de programación compatible con NEAR, como TypeScript. 
 Proceso de compilación y despliegue del contrato inteligente en la testnet 
de NEAR desde Visual Studio Code.
 
MATERIALES. 

 PC 
 Internet 
 Word 
 Visual Studio Code 
 Ubuntu 
 WSL 

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/119d3ede-62e8-47e3-97c0-ef70e4c76d33)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/c35edb35-f110-4c7e-85c8-10973119aa95)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/c77b9371-e829-45c0-9722-777e2113fa4f)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/858a18f7-55a3-4661-b8b5-0d150aaee149)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/4c5f09a4-1662-41da-a9f0-e0ebf39daaa8)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/14b3746e-219a-408f-ad4d-8060df7e33e1)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/a59e25a6-3e78-4489-9aec-5c2948180270)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/c5920204-6ab5-44c6-9e67-acf4ff52540c)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/f4778170-3053-4804-80f3-be1c0dc178df)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/7fa1284a-fd12-45da-8c56-ef0855cc10a5)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/bdbca475-4e40-4b41-bf40-367bf610a039)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/314f1708-5a6d-488a-86de-41559ad930dd)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/16143f41-73c3-4e71-b0db-e724a1c11897)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/7d3e67ff-ce5e-460f-bade-5e91b245ac52)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/46029ce9-8f07-4519-aedd-7ed6fb6ef0a7)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/e417ed15-e437-4e98-b6b0-4894beef4c64)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/836e3240-896d-42a1-81d6-fe7d72340fc8)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/e795940c-8d81-4c29-b499-bc6124881a8e)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/54202c64-263e-44a7-99bd-ddbf54d2eccf)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/3788f338-3fa6-4e3a-a117-e54c29fb3d79)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/9c096859-57aa-4541-8787-8422ee294505)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/b8b9c934-80b6-411b-95f8-dd6668ad63c5)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/6d23d81d-6314-4a8a-9978-07154ddc806a)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/1f3f6ed3-220e-4c89-8fb8-a13440faee56)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/469fa412-e22f-4bf4-9c92-fa6907ce0101)

RESULTADOS 

Como pudimos observar en el proceso de desarrollo de este reporte, se realizó 
exitosamente la conexión de nuestra cuenta de tesnet de nuestra wallet con near, 
así como pudimos correr el contrato inteligente sin ningún problema. 

CONCLUSION 

En conclusión, la práctica de lectura y escritura de un contrato inteligente 
utilizando Visual Studio Code en un entorno Ubuntu a través de WSL, conectado a 
la testnet de NEAR Protocol, ha sido una experiencia enriquecedora y reveladora 
en varios aspectos. 
En primer lugar, la configuración del entorno de desarrollo proporcionó una 
comprensión más profunda de cómo integrar herramientas de desarrollo de código 
abierto en diferentes sistemas operativos, lo que amplió significativamente las 
posibilidades de desarrollo y colaboración. 
La conexión de la cuenta de wallet a la testnet de NEAR Protocol mostró la 
facilidad de interactuar con plataformas blockchain y contratos inteligentes, así 
como la importancia de comprender los principios subyacentes de la tecnología 
para una integración fluida. 
La conexión con la testnet de NEAR Protocol nos ha brindado la oportunidad de 
experimentar con contratos inteligentes en un entorno realista, sin comprometer 
recursos financieros. Hemos podido crear una cuenta de wallet, obtener tokens de 
la testnet y desplegar nuestro contrato inteligente para realizar pruebas y verificar 
su funcionalidad.

DISEÑO DE UN CONTRATO INTELIGENTE 

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/b9a5a497-79c1-4fe9-8aac-62b0428c4eee)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/aaeeaf73-322f-40fb-a5a4-af8ab633b8ed)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/e1311223-6f2d-4ba5-bfdb-e3e01fab575f)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/615f9643-a1f7-4424-9335-99022cdc84ed)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/b8cacc89-9635-4397-99dd-fe041f6bb842)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/8bb8cdcc-e11f-4850-9d57-fce7349fc777)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/e371ec31-cdc1-4d66-b4b1-0426ae26d85a)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/7d3a526a-83cf-45fa-85cc-4dd9f8f11ab5)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/e59ff425-c597-40a2-9422-0a9ca5626dd3)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/5e6efa69-a39c-4357-8fc6-bc02f3ceedf0)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/9cd3f6e2-0b60-4683-a05b-44b5528efafe)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/7526f809-2f2c-4694-b4be-7d8afe231576)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/665d5fe3-112c-49e5-b1b5-2bfb074b3fd8)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/aa74b48e-8d1a-473c-8594-04f7863d8a70)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/16efc5e2-7156-400f-92a1-62becf16c0b8)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/6e01414b-b858-4354-8162-7bbcf941d053)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/6f656e42-1f00-41b5-ba8a-a36cd257d934)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/c7e1a4f7-b190-46ff-890b-2b3f6348c895)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/d12ba2bb-d1bd-41e1-b9e6-1b97458de8d1)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/3965c07e-9f8e-4ac0-ad40-7dd3e1a882eb)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/6c7b78b7-2e09-4561-b4a2-83611324b9f8)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/8fa58f74-47e8-4e25-ae2b-66b9abef6015)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/92aa924e-df1b-4739-804f-2e6230c8840b)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/12ce9adf-74d9-4da7-af97-5f1769a6aaf9)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/f161e21b-4058-462d-80a7-efcae4dba54a)

 
Resultados. 

Como resultado de la práctica, se logró la implementación exitosa de nuevos 
métodos en el código de la aplicación descentralizada (DApp). Estos métodos 
agregan funcionalidades clave que mejoran la experiencia del usuario y amplían 
las capacidades de la DApp en términos de registro de usuarios, carga de 
evidencia de reciclaje, verificación de evidencia existente y gestión de 
recompensas en forma de tokens. 
Los métodos implementados permiten a los usuarios registrarse en la plataforma, 
cargar evidencia de reciclaje en forma de materiales reciclados junto con la 
cantidad correspondiente, verificar la autenticidad de la evidencia existente y 
gestionar las recompensas obtenidas por sus acciones de reciclaje. Estas nuevas 
capacidades proporcionan a los usuarios un mayor control sobre su participación 
en la DApp y les permiten contribuir activamente a iniciativas de reciclaje y 
sostenibilidad. 

CONCLUSIÓN 

En conclusión, la práctica de implementación de nuevos métodos en el código de 
la aplicación descentralizada (DApp) ha sido un paso significativo hacia la mejora 
y expansión de las funcionalidades de la plataforma de reciclaje de basura basada 
en recompensas de tokens.  
La implementación de métodos para el registro de usuarios, carga de evidencia de 
reciclaje, verificación de evidencia existente y gestión de recompensas en forma 
de tokens va permitir a los usuarios involucrarse más activamente en el proceso 
de reciclaje y contribuir de manera significativa a la sostenibilidad ambiental. Estos 
nuevos métodos brindan a los usuarios mayor control sobre sus acciones dentro 
de la plataforma y les permiten ser recompensados de manera justa por sus 
contribuciones al reciclaje. 
Además, la implementación de los métodos se llevó a cabo siguiendo las mejores 
prácticas de desarrollo de software y garantizando la seguridad y la integridad de 
la DApp. Esto demuestra un compromiso continuo con la calidad y la excelencia 
en el desarrollo de aplicaciones descentralizadas basadas en tecnología 
blockchain. 