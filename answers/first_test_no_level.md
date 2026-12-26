Es el caso clásico del **algoritmo de Grover** (búsqueda en una lista no ordenada). Para \(N=8\) necesitas **3 qubits** y **2 iteraciones** de Grover, y obtienes el elemento marcado con probabilidad \(\approx 94.5\%\).

## Idea del algoritmo

Con \(N=8=2^3\), trabajas con \(n=3\) qubits:

1. **Inicializar** en \(|000\rangle\).
2. **Superposición uniforme**: aplicar \(H\) a los 3 qubits →
   \[
   |s\rangle = \frac{1}{\sqrt{8}}\sum_{x=0}^{7}|x\rangle
   \]
3. **Iteración de Grover** (repetir \(k\) veces):
   - **Oráculo** \(O\): invierte la fase del estado marcado, \(O|x\rangle = -|x\rangle\) si \(x\) es el marcado.
   - **Difusión** \(D\): inversión respecto a la media, \(D = 2|s\rangle\langle s| - I\).
4. **Medir** los 3 qubits.

## ¿Cuántas iteraciones?

Con \(\theta = \arcsin(1/\sqrt{8})\), tras \(k\) iteraciones la probabilidad de acertar es

\[
P(k) = \sin^2\big((2k+1)\theta\big)
\]

| Iteraciones \(k\) | \(P(\text{marcado})\) |
|---|---|
| 0 | 12.5 % |
| 1 | 78.1 % |
| **2** | **94.5 %** ✅ |
| 3 | 33.0 % (¡empeora!) |

El óptimo es \(k \approx \frac{\pi}{4}\sqrt{N} = 2.22 \Rightarrow \lfloor\cdot\rceil = 2\). Ojo: **no conviene pasarse de iteraciones**, porque la amplitud "sobrerrota" y la probabilidad baja. Si quieres acercarte más al 100 %, repite el experimento completo y quédate con el resultado más frecuente (2 ejecuciones dan \(\ge 99.7\%\)).

## Circuito y código (Qiskit)

El oráculo para un elemento arbitrario se construye así: aplicar \(X\) en los qubits donde el objetivo tiene 0 (para llevar \(|m\rangle \to |111\rangle\)), aplicar una \(Z\) multicontrolada (CCZ) que invierte la fase de \(|111\rangle\), y deshacer las \(X\). La difusión es \(H^{\otimes3} X^{\otimes3} \cdot \text{CCZ} \cdot X^{\otimes3} H^{\otimes3}\). La CCZ se implementa como \(H\) en el qubit 2 + Toffoli + \(H\).

```python
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator

N = 3                 # 2^3 = 8 elementos
MARKED = "101"        # elemento marcado (índice 5)

def ccz(qc):
    # Z controlada por q0 y q1, actuando sobre q2
    qc.h(2)
    qc.ccx(0, 1, 2)
    qc.h(2)

def oracle(marked):
    qc = QuantumCircuit(N)
    # bit de q_b = marked[N-1-b]  (el más a la izquierda es q2)
    zeros = [b for b in range(N) if marked[N - 1 - b] == "0"]
    for b in zeros:
        qc.x(b)            # |marked> -> |111>
    ccz(qc)                # invierte la fase de |111>
    for b in zeros:
        qc.x(b)            # deshacer
    return qc

def diffusion():
    qc = QuantumCircuit(N)
    qc.h(range(N))
    qc.x(range(N))
    ccz(qc)
    qc.x(range(N))
    qc.h(range(N))
    return qc

def grover(marked, iterations=2):
    qc = QuantumCircuit(N, N)
    qc.h(range(N))                              # superposición uniforme
    for _ in range(iterations):
        qc.compose(oracle(marked), inplace=True)
        qc.compose(diffusion(), inplace=True)
    qc.measure(range(N), range(N))
    return qc

circuit = grover(MARKED, iterations=2)

sim = AerSimulator()
counts = sim.run(transpile(circuit, sim), shots=1024).result().get_counts()
print(counts)   # '101' debería aparecer ~94.5 % de las veces
```

Salida típica (con 1024 disparos): `{'101': ~968, ...}` y el resto repartido entre los demás estados.

## Por qué merece la pena

- Clásicamente, el peor caso son ~8 comprobaciones (7 si deduces el último).
- Grover usa **2 consultas al oráculo**, complejidad \(O(\sqrt{N})\) frente a \(O(N)\).

Nota: en tu entorno no está instalado Qiskit (`ModuleNotFoundError`). Para ejecutarlo: `python3 -m venv .venv && source .venv/bin/activate && pip install qiskit qiskit-aer`. Si quieres, te lo instalo y lo ejecuto para ver los resultados reales.