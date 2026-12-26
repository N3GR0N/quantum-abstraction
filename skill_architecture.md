# Marco Arquitectónico y Estándar de Formato de Skills (`SKILL.md`)

> **Borrador anterior; la taxonomía de niveles está en revisión.**

> **Nota para la dirección de tesis:** Este documento formaliza la arquitectura de abstracción en software cuántico, la estructura de directorios y las especificaciones técnicas que rigen la construcción de cada *skill* (habilidad modular para agentes de IA) dentro del repositorio de investigación.

---

## 1. Fundamentación Teórica y Arquitectónica

El desarrollo de software cuántico en la era NISQ (*cuántica de escala intermedia ruidosa*) sufre de un fuerte acoplamiento vertical: el desarrollador debe gestionar simultáneamente la semántica del problema, la lógica algorítmica y las restricciones físicas del hardware (conectividad de qubits, compuertas nativas y ruido).

Para mitigar esto mediante agentes asistidos por LLM, se diseña un ecosistema de **skills estratificadas por niveles de abstracción**, evitando fugas de abstracción y optimizando el consumo de contexto del modelo.

### Taxonomía de Capas del Ecosistema Cuántico

| Nivel | Capa Arquitectónica | Skill Asociada | Responsabilidad y Frontera de Abstracción |
| :--- | :--- | :--- | :--- |
| **0 (Raíz)** | Orquestación | `quantum-abstraction` | Analiza acoplamientos, decide el nivel adecuado y delega a sub-skills. |
| **1** | Dominio / Problema | `quantum-problem-modeling` | Formulación matemática (QUBO, Ising, Hamiltoniano) agnóstica a circuitos. |
| **2** | Algorítmico / Lógico | `quantum-algorithm-design` | Oráculos, *ansätze* y subrutinas lógicas independientes de topología. |
| **3** | Interfaz / Middleware | `quantum-sdk-bridge` | Traducción a representaciones intermedias (OpenQASM, QIR) y adaptadores de SDK. |
| **4** | Ejecución / Hardware | `quantum-hardware-mapping` | Transpilación, mapeo de qubits físicos y mitigación de errores. |

---

## 2. Arquitectura de Carga Progresiva (*Revelación progresiva (progressive disclosure)*)

Para maximizar la precisión del agente, reducir latencia y evitar alucinaciones por saturación de contexto, las skills siguen un modelo de **carga progresiva en 3 etapas**:

1. **Nivel 1 — Metadata (~100 tokens):** Al iniciar, el agente *solo* lee el `name` y la `description` de todas las skills disponibles para decidir cuál activar.
2. **Nivel 2 — Instrucciones (< 5000 tokens / < 500 líneas):** Al activarse una skill, el agente carga el cuerpo completo de `SKILL.md`. Debe mantenerse conciso y estructurado.
3. **Nivel 3 — Recursos bajo demanda:** Archivos auxiliares (`references/`, `scripts/`, `assets/`) se cargan o ejecutan *únicamente* si una instrucción específica dentro de `SKILL.md` lo solicita.

---

## 3. Estructura de Directorios de una Skill

Cada skill debe residir en su propio directorio, cuyo nombre debe coincidir exactamente con el campo `name` definido en su cabecera:

```text
quantum-abstraction/
├── SKILL.md                  # Archivo principal obligatorio (Encabezado YAML + Instrucciones)
├── scripts/                  # (Opcional) Código ejecutable autocontenido (ej. validadores QASM)
│   └── validate_ir.py
├── references/               # (Opcional) Documentación técnica profunda cargada bajo demanda
│   ├── REFERENCE.md          # Detalles técnicos de SDKs o patrones
│   ├── FORMS.md              # Plantillas y estructuras de datos esperadas
│   └── domain_patterns.md    # Reglas específicas de dominio cuántico
└── assets/                   # (Opcional) Plantillas estáticas, diagramas o datasets de prueba
```

### Reglas para Directorios Opcionales
* **`scripts/`:** Deben ser autocontenidos (o declarar explícitamente sus dependencias), manejar casos límite y emitir mensajes de error descriptivos que el agente pueda interpretar para autocorregirse.
* **`references/`:** Deben ser archivos `.md` pequeños y altamente enfocados en un solo tema para minimizar el consumo de tokens al ser leídos bajo demanda.
* **`assets/`:** Recursos estáticos de solo lectura (plantillas base de circuitos, configuraciones de topologías, etc.).

---

## 4. Especificación Formal del Archivo `SKILL.md`

Todo archivo `SKILL.md` se divide en dos secciones: **Encabezado YAML** (metadatos de control) y **Contenido del Cuerpo** (instrucciones operativas en Markdown).

### 4.1. Reglas del Encabezado YAML

| Campo | Requerido | Restricciones y Formato |
| :--- | :--- | :--- |
| **`name`** | **Sí** | • Máximo **64 caracteres**.<br>• Solo letras minúsculas (`a-z`), números (`0-9`) y guiones medios (`-`).<br>• **No** puede empezar ni terminar con números ni guiones.<br>• Debe coincidir exactamente con el nombre de su carpeta padre.<br>• *Válido:* `quantum-abstraction` / *Inválido:* `Quantum-Abstraction`, `-quantum1` |
| **`description`** | **Sí** | • Entre **1 y 1024 caracteres**.<br>• Debe explicar **qué** hace la skill y **cuándo** debe ser invocada por el agente de la forma más precisa posible para evitar falsos positivos o alucinaciones. |
| **`license`** | No | • Nombre corto y estándar de la licencia (ej. `MIT`, `Apache-2.0`). Sin texto adicional. |
| **`compatibility`**| No | • Entre **1 y 500 caracteres**.<br>• Especifica requisitos de entorno, hardware, SDKs o marcos de trabajo necesarios (ej. `Python >=3.10, Qiskit >=1.0, PennyLane`). |
| **`metadata`** | No | • Mapa arbitrario de pares `clave: "valor"` (ambos tipo cadena de texto) para trazabilidad académica o de versionado (ej. `author`, `version`, `layer`). |

### 4.2. Reglas del Cuerpo

* **Límite de extensión:** Mantener estrictamente **por debajo de las 500 líneas** (y < 5000 tokens). Si la lógica supera este umbral, delegar detalles técnicos hacia `references/`.
* **Estructura recomendada:**
  1. **Instrucciones paso a paso:** Flujo determinista que el agente debe ejecutar.
  2. **Ejemplos de Entrada / Salida:** Pares concretos de entrada y salida esperada (*aprendizaje con pocos ejemplos*).
  3. **Casos límite:** Cómo actuar ante ambigüedades, falta de dependencias o código altamente acoplado.
  4. **Punteros a recursos:** Indicaciones explícitas de cuándo leer `references/` o ejecutar `scripts/`.

---

## 5. Plantilla Estándar Aplicada (`quantum-abstraction/SKILL.md`)

A continuación se presenta el formato canónico bajo esta especificación:

```markdown
---
name: quantum-abstraction
description: Analiza, diseña y refactoriza código de computación cuántica e híbrida para desacoplar la lógica del algoritmo de los SDKs específicos (Qiskit, Cirq, PennyLane) y del hardware físico. Usar siempre que el usuario pida abstraer circuitos, migrar entre frameworks cuánticos o diseñar arquitecturas cuánticas modulares.
license: MIT
compatibility: Python 3.10+, agnóstico a SDK (soporta traducción conceptual entre Qiskit, PennyLane, Cirq y OpenQASM 3.0).
metadata:
  version: "1.0.0"
  layer: "0-orchestrator"
  domain: "quantum-software-engineering"
---

# Instrucciones de Ejecución

Cuando esta skill sea invocada, seguí estrictamente estos pasos:

## Paso 1: Diagnóstico de Nivel de Abstracción
Identificá en qué capa se encuentra el código o requerimiento del usuario:
1. **Problema Matemático** (ej. grafo MaxCut, matriz QUBO).
2. **Circuito Lógico** (compuertas estándar sin restricciones de topología).
3. **Código Acoplado a SDK/Hardware** (llamadas directas a `QuantumCircuit`, `qml.device`, transpiladores específicos).

## Paso 2: Aplicación de Patrones de Desacoplamiento
- Si el código está acoplado a un SDK, proponé una interfaz abstracta utilizando el patrón **Adaptador** o **Estrategia**.
- Separá la definición del *ansatz* u oráculo de la configuración del *backend de ejecución* (simulador o QPU).
- Para ver ejemplos detallados de patrones de diseño por SDK, consultá `references/REFERENCE.md`.

## Paso 3: Validación y Entrega
- Entregá el código refactorizado manteniendo la semántica cuántica original.
- Si se genera representación intermedia (OpenQASM), ejecutá `scripts/validate_ir.py` (si está disponible en el entorno) para verificar sintaxis.

## Ejemplos (Entrada / Salida)

### Entrada
> "Tengo este circuito Bell en Qiskit y quiero que mi sistema no dependa directamente de IBM para poder probarlo luego en PennyLane."

### Salida Esperada
1. Definición de una interfaz base abstracta `QuantumBackendInterface`.
2. Implementación concreta `QiskitBellAdapter`.
3. Explicación breve de cómo inyectar un futuro `PennyLaneBellAdapter` sin modificar el flujo principal.


## Casos Límite
- **Código con ruido o calibración física explícita:** No eliminar las configuraciones de mitigación de errores; encapsularlas dentro de un objeto de configuración de ejecución (`ExecutionConfig`) pasado al adaptador.
- **Falta de contexto sobre el SDK destino:** Utilizar OpenQASM 3.0 o pseudocódigo estructural tipado en Python como representación intermedia neutral.
```
