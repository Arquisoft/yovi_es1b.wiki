El equipo tuvo que tomar decisiones para desarrollar el proyecto.

# Base de Datos

## Contexto y problema
Se está desarrollando una aplicación utilizando: React en el frontend y un backend híbrido con Node.js y Rust. A pesar de que el equipo tiene una base sólida en bases de datos relacionales (SQL), se plantea la necesidad de una estructura de datos más flexible y compatible.

## Decisión
El equipo ha decidido utilizar MongoDB como base de datos principal, a pesar de la experiencia previa con sistemas SQL.

## Justificación
Aunque SQL es un terreno más seguro para el equipo, los siguientes puntos justifican el salto a NoSQL:
* **Esquema flexible**: Sobre todo en las etapas iniciales del proyecto, los requisitos de datos crecen de manera rápida.
* **Alineación con JSON**: El flujo de datos entre React y Node.js es naturalmente JSON. MongoDB almacena documentos en formato BSON, eliminando la fricción de mapeo que suele ocasionar utilizar SQL.
* **Integración con el Stack**: 
  - Node.js: El ecosistema de Mongoose (MongoDB Driver) es maduro y altamente performante.
  - Rust: El driver oficial de MongoDB para Rust está muy bien mantenido y aprovecha la seguridad de tipos de Rust para manejar documentos BSON.
* **Escalabilidad horizontal**: MongoDB proporciona una solución sencilla si la carga de datos crece exponencialmente.

## Desafíos identificados
Como equipo con experiencia únicamente en SQL, se reconocen los siguientes retos:
| Riesgo | Plan de Actuación
| :--- | :--- |
| **Falta de experiencia** | Necesidad de invertir tiempo en investigar MongoDB y aprender a manejarlo. |
| **Consistencia de datos** | Implementar validaciones a nivel de aplicación. |
| **Relaciones complejas** | Aprender a usar la agregación de MongoDB y el embebido de documentos. |

## Consecuencias
* Positivas: Mayor velocidad de desarrollo inicial y facilidad para manejar datos no estructurados.
* Negativas: Curva de aprendizaje inicial para el equipo, riesgo de duplicidad de datos si no se diseña bien el esquema.
