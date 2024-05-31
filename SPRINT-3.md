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
