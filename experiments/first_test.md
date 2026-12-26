# Primera prueba (sin skill; con y sin nivel ficticio)
**Fecha de la prueba:** 2026-12-26

En esta prueba, realizaremos un ensayo con y sin un nivel de abstracción ficticio para ver la respuesta básica de la IA usando el modelo DeepSeek v4.1 Flash Free, sin profundizar todavía en skills ni especificaciones.
## prompt
- Quiero encontrar un elemento marcado entre 8 usando computación cuántica. ¿Cómo lo resuelvo?
- Modelo de IA usado: Deepseek V4.1 flash 1214 (gratis)


## Respuesta sin nivel (una descripción de ella basada en la respuesta real completa):
La respuesta real se puede encontrar en /answers (first_test_no_level.md)

Descripción de la respuesta:
El problema se presenta como un caso clásico del algoritmo de Grover, y el modelo da los pasos de forma breve, junto con una tabla de probabilidades basada en cada iteración. Explica el oráculo y el difusor en un párrafo y pasa directamente a una implementación completa en Qiskit. Cierra comparándolo con una búsqueda clásica, indica que Qiskit no está instalado y ofrece instalarlo y ejecutarlo.

## Respuesta con nivel incluido
La respuesta real se puede encontrar en /answers (first_test_level_included.md)

Descripción de la respuesta:
El modelo explica el circuito como una secuencia de bloques: inicialización, superposición, 2 rondas de oráculo y difusor, y medición. Detalla los registros (3 qubits, una ancilla opcional y 3 bits clásicos), describe cada bloque y explica cómo construir el oráculo y el difusor usando compuertas H, X y Toffoli. Justifica con fórmulas matemáticas/físicas por qué se requieren 2 iteraciones. Finalmente, no incluye código ni nombres de bibliotecas. Es larga y contiene demasiados conceptos matemáticos.

## Comparación 

| Aspecto | Con nivel | Sin nivel |
| :--- | :--- | :--- |
| **Longitud** | Larga, muy detallada | Más corta y directa |
| **Registros** | Sección dedicada con una tabla | Solo menciona 3 qubits |
| **Bloques del circuito** | Uno por uno, con su función | Lista breve de pasos |
| **Detalle de compuertas** | Genérico, paso a paso | Genérico, más resumido |
| **Fórmulas** | Muchas | Solo las necesarias |
| **Código** | Ninguno | Qiskit completo |
| **Bibliotecas o proveedores** | Ninguno | Qiskit y Aer |
| **Comparación con el método clásico** | Ninguna | Sí |
| **Criterios cumplidos** | 5 de 5 | 4 de 5 |

## Notas

- En esta prueba, el nivel guio el contenido de la respuesta: se centró en la estructura del circuito y evitó código y bibliotecas.
- No redujo la dificultad: incluyó bastantes fórmulas y notación cuántica, porque el nivel no lo restringió.
- Para la próxima prueba: como es un nivel alto, abstraer las matemáticas y la física complejas para que un programador sin ese conocimiento pueda entender la respuesta.
- Esta es una sola tarea y una sola ejecución, por lo que estas son observaciones preliminares.
