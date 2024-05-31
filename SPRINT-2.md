DISEÑO DE MUCKUP

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/9fc240b8-fe5a-4ce2-8f0b-61ff3dc1c1a1)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/39ffdb0b-2131-47dc-9cb5-72c563731fd1)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/a85b9d15-959d-423d-8763-76f4f21a12b1)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/c250c18a-aa33-4bfc-804d-c0d2026419f0)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/1298d727-0c86-4b49-88f3-bf5a06f0d123)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/89bd1fd4-5833-4856-bb3b-90dc6db0a4e1)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/27899f4c-c668-4ae6-b1ad-7cc6f9e2ff3b)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/14a43042-a50c-4e35-891d-2ccc54c855ac)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/a74103da-02bc-4feb-9b98-3ae137d7e816)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/fa7b6275-cd7f-4d7d-a008-9c80f5d30921)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/95dfb9f6-38b5-4062-b242-39971eb221fa)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/f6e39662-cf89-437a-bf9d-d5f704388ed5)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/80ae7a06-f323-4198-b0c1-c8095eb5068d)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/1e0093c0-b07a-4390-b722-6a6bc2d0b627)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/71efcbd2-6a94-44aa-8059-70b1ea68c8e7)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/6dcbd695-f67e-476c-a3cc-452a98b91b17)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/f0a25d91-0f84-4de8-9303-494740d8a33a)

RESULTADOS 
 
Reciclaje (wondershare.com)

CONCLUSIÓN 

La plataforma digital Recycle Nexuz emerge como una respuesta innovadora a la 
creciente conciencia ambiental y la necesidad de prácticas sostenibles. A través de su 
enfoque en la simplicidad y la seguridad, ofrece a los usuarios una experiencia interactiva 
y personalizada que fomenta el reciclaje y la recompensa. Al simplificar el proceso de 
reciclaje y recompensa, la plataforma busca no solo informar y educar, sino también 
inspirar y motivar a las personas a adoptar hábitos más responsables. La autenticación 
segura y la accesibilidad se destacan como características clave, junto con la ubicación 
de puntos de reciclaje cercanos y un sistema de recompensas basado en tokens. En este 
sentido, Recycle Nexuz no solo se posiciona como una herramienta tecnológica 
avanzada, sino también como un catalizador para el compromiso con el medio ambiente. 
Su objetivo principal es transformar la conciencia ambiental en acciones tangibles y 
gratificantes, convirtiendo el reciclaje en una experiencia interactiva y enriquecedora para 
todos los usuarios. Con esta iniciativa, se establece un nuevo estándar en la promoción 
de prácticas sostenibles, demostrando que la tecnología puede ser una aliada poderosa 
en la búsqueda de un futuro más verde y equitativo.

DIAGRAMAS

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/bce90791-2c04-4266-bd44-938887a523df)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/411cffa1-a5a1-404f-a368-9dac3c3cd46b)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/e6d83d51-48ca-4d23-a111-e9116afa9433)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/cc065ccc-1864-4d69-a3c9-53b5087c2b53)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/75e436c7-2725-45b8-9405-7a8386e1defe)

![image](https://github.com/SistemasTecTlaxiaco/recyclenexus3.0/assets/90206458/723a0994-11db-4242-a330-582a27c746ab)

CODIGOS 

Primera clase Código; 
contract Usuario { 
struct Usuario { 
uint128 balanceToken; 
string direccion; 
uint32 idUsuario; 
} 
function depositarMaterial(uint128 cantidad, string memoria _direccion) public { 
Usuario storage usuario = usuarios[msg.sender]; 
usuario.balanceToken += cantidad; 
usuario.direccion = _direccion; 
} 
function retirarRecompensa(uint32 idRecompensa, uint128 cantidad) public { 
Usuario storage usuario = usuarios[msg.sender]; 
require(usuario.balanceToken >= cantidad, "Saldo insuficiente"); 
usuario.balanceToken -= cantidad; 
near_sdk::transfer(usuario.direccion, cantidad);  } 
mapping(address => Usuario) usuarios; 
} 
Segunda clase 
contract Usuario { 
public func simularComportamiento(string material, string tipoMaterial) -> String { 
string resultado = ""; 
     match (material, tipoMaterial) { 
      ("madera", "pino") => resultado = "El pino es ligero y facil de trabajar."; 
       ("madera", "roble") => resultado = "El roble es denso y resistente."; 
       ("metal", "acero") => resultado = "El acero es fuerte y duradero."; 
       ("metal", "aluminio") => resultado = "El aluminio es ligero y maleable."; 
       _ => resultado = "Material desconocido."; 
     } 
     return resultado; 
   } 
} 
 
 
 
 
Tercera clase 
import "usuario.near"; 
contract ControlAcceso { 
   public func verificarAcceso(string rol, string areaAcceso) -> bool { 
   let usuario = Usuario::new(env!("USER_CONTRACT_ID")); 
   let accesoPermitido = false; 
     match (rol) { 
      "administrador" => { 
        accesoPermitido = true; 
      } 
       "operador" => { 
         if (areaAcceso == "produccion") { 
           accesoPermitido = usuario.tienePermisoProduccion(); 
         } else { 
           accesoPermitido = true; 
        } 
      } 
       "usuario" => { 
         accesoPermitido = areaAcceso == "publica"; 
       } 
      _ => {} 
    } 
     if (!accesoPermitido) { 
let archivo_log = File::open("denegacion_acceso.log", "a"); 
archivo_log.write_line(format!("Acceso denegado para {} en {}", rol, areaAcceso)); 
archivo_log.close();    } 
 
     // Devolver el resultado de la verificación 
     return accesoPermitido; 
  } 
} 
 
 
 
 
 
 
 
 
 
Cuarta clase 
import "usuario.near"; 
contract ControlAcceso { 
public func verificarAcceso(string rol, string areaAcceso) -> bool { 
     let usuario = Usuario::new(env!("USER_CONTRACT_ID")); 
     let accesoPermitido = false; 
     match (rol) { 
      "administrador" => accesoPermitido = true; 
       "operador" => { 
         if (areaAcceso == "produccion") { 
           accesoPermitido = usuario.tienePermisoProduccion(); 
         } else { 
           accesoPermitido = true; 
         } 
      } 
       "usuario" => { 
         accesoPermitido = areaAcceso == "publica"; 
       } 
      _ => {} 
    } 
    return accesoPermitido; 
  } 
} 
 
 
 
 
 
 
Quinto diagrama 
import "usuario.near"; 
contract ControlAcceso { 
   public func verificarAcceso(string rol, string areaAcceso) -> bool { 
    let usuario = Usuario::new(env!("USER_CONTRACT_ID")); 
     let accesoPermitido = false; 
     match (rol) { 
       "administrador" => { 
         accesoPermitido = true; 
      } 
       "operador" => { 
         if (areaAcceso == "produccion") { 
           accesoPermitido = usuario.tienePermisoProduccion(); 
         } else { 
          accesoPermitido = true; 
        } 
      } 
        "usuario" => { 
         accesoPermitido = areaAcceso == "publica"; 
      } 
      _ => {} 
    } 
if (!accesoPermitido) { 
// Registrar la denegación de acceso en un archivo de log 
let archivo_log = File::open("denegacion_acceso.log", "a"); 
archivo_log.write_line(format!("Acceso denegado para {} en {}", rol, areaAcceso)); 
archivo_log.close();    } 
    return accesoPermitido; 
  } 
  
 public func registrarDenegacion(string rol, string areaAcceso) { 
   let archivo_log = File::open("denegacion_acceso.log", "a"); 
     archivo_log.write_line(format!("Acceso denegado para {} en {}", rol, areaAcceso)); 
     archivo_log.close(); 
     let db = Database::new(env!("DATABASE_URL")); 
 
     let mut denegacion = Denegacion::new(); 
     denegacion.rol = rol; 
     denegacion.area_acceso = areaAcceso; 
     denegacion.fecha_hora = Timestamp::now(); 
     db.save(&denegacion); 
  } 
} 
struct Denegacion { 
  string rol; 
   string area_acceso; 
   Timestamp fecha_hora; 
} 
 
 
 

RESULTADOS 

El resultado de esta práctica será un diagrama de clases detallado y bien 
estructurado, diseñado utilizando architect, que servirá como base para la 
implementación de Smart Contracts en una plataforma blockchain. El diagrama de 
clases incluirá los siguientes elementos: 
Se identificarán las clases principales del sistema, incluyendo todas las entidades 
relevantes involucradas en la lógica de negocio de los Smart Contracts. Para cada 
clase, se especificarán los atributos y métodos necesarios para representar 
adecuadamente la funcionalidad del sistema. Esto incluirá tanto atributos de datos 
como métodos de interacción y manipulación de la información. 
Así como también, Se definirán las relaciones entre las diferentes clases del 
sistema, incluyendo asociaciones, agregaciones, composiciones y herencias, 
según sea necesario para modelar correctamente la estructura del sistema. 
El resultado final es el diagrama de clases completo y bien diseñado que 
proporcionará una representación clara y precisa de la estructura estática del 
sistema basado en Smart Contracts. Este diagrama servirá como guía para el 
desarrollo e implementación de los Smart Contracts en una plataforma blockchain, 
asegurando la viabilidad y la eficacia del sistema en un entorno real de negocio. 

CONCLUSIÓN 

En esta práctica, se ha llevado a cabo el diseño de un diagrama de clases 
utilizando architect para la próxima implementación de Smart Contracts en una 
plataforma blockchain. Durante el proceso, se han logrado varios objetivos clave 
que contribuirán al éxito del proyecto. 
En primer lugar, se adquirió un profundo entendimiento de los conceptos 
fundamentales de los Smart Contracts y su aplicación en diversos escenarios de 
negocio. Esto proporcionó el contexto necesario para identificar las entidades 
principales y definir la funcionalidad requerida en el sistema. 
Además, se dominó el uso de architect como herramienta de modelado visual, 
permitiendo la creación y edición efectiva del diagrama de clases. Se 
aprovecharon las funcionalidades de la herramienta para representar claramente 
la estructura estática del sistema y documentar adecuadamente cada elemento del 
diagrama. 
Durante el diseño del diagrama de clases, se aplicaron buenas prácticas de diseño 
y se utilizaron patrones de diseño relevantes para optimizar la modularidad, la 
reutilización y la escalabilidad del sistema. Esto garantizará la viabilidad y 
mantenibilidad del sistema a largo plazo.