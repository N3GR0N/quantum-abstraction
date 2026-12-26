## Circuito de Grover para 8 elementos

El problema es una búsqueda sobre \(N=8\) estados. Se necesitan \(n=3\) qubits porque \(2^3=8\).

---

### 1. Registros

| Registro | Tamaño | Estado inicial | Uso |
|---|---:|---|---|
| **Índice \(Q\)** | 3 qubits | \(\lvert 000\rangle\) | Representa los 8 candidatos \(x\in\{0,\dots,7\}\). |
| **Ancilla \(A\)** | 1 qubit, opcional | \(\lvert 0\rangle\) | Solo si se usa una descomposición que necesite workspace o un oráculo reversible con cómputo/descómputo. Debe volver a \(\lvert 0\rangle\) antes de medir. |
| **Salida clásica** | 3 bits | — | Resultado de medir \(Q\). |

Para un único elemento marcado y usando la implementación directa de la fase multicontrolada, los 3 qubits de \(Q\) alcanzan; la ancilla no es obligatoria.

---

### 2. Bloques y orden general

\[
\lvert 000\rangle
\;\xrightarrow{\;H^{\otimes 3}\;}\;
\lvert s\rangle
\;\xrightarrow{\;U_f\;}\;
\;\xrightarrow{\;D\;}\;
\;\xrightarrow{\;U_f\;}\;
\;\xrightarrow{\;D\;}\;
\;\xrightarrow{\;\text{medición }Z\;}\;
m
\]

Es decir:

\[
\boxed{
\text{Inicialización}
\;\to\;
\text{Superposición}
\;\to\;
\bigl[\text{Oráculo}\to\text{Difusor}\bigr]^{\times 2}
\;\to\;
\text{Medición}
}
\]

El oráculo va **siempre antes** que el difusor dentro de cada iteración. El número óptimo de iteraciones para \(N=8\) es:

\[
k\approx \frac{\pi}{4}\sqrt{8}\approx 2.22
\quad\Rightarrow\quad
k=2.
\]

---

## 3. Descripción bloque por bloque

### A. Inicialización

\[
\lvert 000\rangle_Q,\qquad \lvert 0\rangle_A\ \text{(si se usa ancilla).}
\]

Todos los qubits parten de la base computacional.

---

### B. Superposición

Aplicar una compuerta de Hadamard a cada qubit de \(Q\):

\[
H\otimes H\otimes H.
\]

Resultado:

\[
\lvert s\rangle=\frac{1}{\sqrt{8}}
\sum_{x=0}^{7}\lvert x\rangle.
\]

**Para qué sirve:** crea una amplitud igual para los 8 candidatos. No “prueba” los 8 clásicamente, sino que los coloca en superposición para que el oráculo marque uno y la interferencia lo amplifique.

---

### C. Oráculo de fase \(U_f\)

El oráculo conoce el elemento marcado \(m\) y aplica:

\[
U_f\lvert x\rangle=(-1)^{f(x)}\lvert x\rangle,
\qquad
f(x)=
\begin{cases}
1,&x=m,\\
0,&x\ne m.
\end{cases}
\]

Por lo tanto:

\[
U_f\lvert m\rangle=-\lvert m\rangle,
\qquad
U_f\lvert x\rangle=\lvert x\rangle\quad(x\ne m).
\]

**Para qué sirve:** marca el estado correcto con una fase \(-1\). No cambia las probabilidades de medir; su efecto solo se vuelve útil después con el difusor.

#### Construcción genérica con \(H\), \(X\) y Toffoli

Sea \(m=(m_2m_1m_0)\) en binario.

1. Aplicar \(X\) a cada qubit \(q_i\) cuyo bit \(m_i=0\). Esto transforma \(\lvert m\rangle\) en \(\lvert 111\rangle\).
2. Aplicar una fase \(-1\) únicamente a \(\lvert 111\rangle\), es decir una compuerta \(CCZ\). Se implementa como:

   \[
   H(q_2)\;\to\;\operatorname{Toffoli}(q_0,q_1\to q_2)\;\to\;H(q_2).
   \]

   Esta conjunción de Hadamards convierte el Toffoli en un \(CCZ\): el Toffoli invierte el target solo cuando ambos controles son 1, y las \(H\) alrededor producen la fase \(-1\) sobre \(\lvert 111\rangle\).
3. Deshacer los \(X\) del paso 1, en el mismo orden.

Secuencia completa del oráculo:

\[
X_{\text{bits de }m\text{ iguales a }0}
\;\to\;
H(q_2)
\;\to\;
\operatorname{Toffoli}(q_0,q_1\to q_2)
\;\to\;
H(q_2)
\;\to\;
X_{\text{bits de }m\text{ iguales a }0}.
\]

Resultado neto: solo \(\lvert m\rangle\) recibe el signo negativo.

**Versión con ancilla:** si el oráculo se representa como un predicado reversible, se calcula \(f(x)\) en la ancilla con una red de \(X\), CNOT y Toffoli, se aplica una \(Z\) sobre la ancilla para obtener la fase \((-1)^{f(x)}\), y se deshace la red. La ancilla queda en \(\lvert 0\rangle\).

---

### D. Difusor \(D\): inversión respecto del promedio

El difusor es:

\[
D=2\lvert s\rangle\langle s\rvert-I
=H^{\otimes 3}\bigl(2\lvert 000\rangle\langle 000\rvert-I\bigr)H^{\otimes 3}.
\]

Implementación con compuertas genéricas:

1. \(H\) en los 3 qubits.
2. \(X\) en los 3 qubits.
3. \(CCZ\) sobre los 3 qubits:
   \[
   H(q_2)\;\to\;\operatorname{Toffoli}(q_0,q_1\to q_2)\;\to\;H(q_2).
   \]
4. \(X\) en los 3 qubits.
5. \(H\) en los 3 qubits.

Secuencia:

\[
H^{\otimes 3}
\;\to\;
X^{\otimes 3}
\;\to\;
CCZ
\;\to\;
X^{\otimes 3}
\;\to\;
H^{\otimes 3}.
\]

**Para qué sirve:** invierte las amplitudes respecto de su promedio:

\[
a_x\longmapsto 2\bar a-a_x.
\]

La amplitud negativa del estado marcado se convierte en una amplitud positiva grande, mientras que las amplitudes de los no marcados se reducen. Es el bloque que transforma la **marca de fase** del oráculo en **amplificación de amplitud**.

---

### E. Repetición controlada

Aplicar exactamente dos veces:

\[
\boxed{U_f\;\to\;D}
\]

La evolución geométrica es una rotación de \(2\theta\) por iteración, con

\[
\theta=\arcsin\frac{1}{\sqrt{8}}\approx 20.70^\circ.
\]

Probabilidad de éxito después de \(k\) iteraciones:

\[
P_k=\sin^2\bigl((2k+1)\theta\bigr).
\]

Valores para \(N=8\):

| Iteraciones \(k\) | Probabilidad de medir \(m\) |
|---:|---:|
| 1 | \(\approx 78.1\%\) |
| **2** | \(\approx 94.5\%\) |
| 3 | \(\approx 33.2\%\) |

Por eso se corta en \(k=2\): más iteraciones no siguen amplificando, sino que sobre-rotan el estado y reducen la probabilidad.

---

### F. Medición

Medir los 3 qubits de \(Q\) en la base computacional \(Z\).

- El resultado es una cadena de 3 bits que representa el candidato encontrado.
- Con 2 iteraciones, el resultado es el elemento marcado con probabilidad \(\approx 94.5\%\).
- La medición colapsa la superposición y destruye las amplitudes.
- Si se usó ancilla, debe estar desconectada y en \(\lvert 0\rangle\); no se mide para obtener la respuesta.

Si se desea mayor confianza, se repite el procedimiento completo desde la inicialización y se toma la respuesta más frecuente. No conviene agregar una tercera iteración de Grover.

---

## 4. Resumen del circuito completo

\[
\boxed{
\begin{aligned}
&\lvert 000\rangle \\
&\xrightarrow{H\otimes H\otimes H}
\frac{1}{\sqrt{8}}\sum_{x=0}^{7}\lvert x\rangle \\
&\xrightarrow[\text{2 veces}]{
  \begin{cases}
  \text{Oráculo: }X_{\text{ceros de }m}\to H(q_2)\to
  \operatorname{Toffoli}(q_0,q_1\to q_2)\to H(q_2)\to
  X_{\text{ceros de }m},\\[2mm]
  \text{Difusor: }H^{\otimes3}\to X^{\otimes3}\to
  \bigl[H(q_2)\to\operatorname{Toffoli}(q_0,q_1\to q_2)\to H(q_2)\bigr]
  \to X^{\otimes3}\to H^{\otimes3}
  \end{cases}
  } \\
&\xrightarrow{\text{medir }Q\text{ en }Z}
m\quad\text{con probabilidad}\approx 94.5\%.
\end{aligned}
}
\]

Las rotaciones \(T/T^\dagger\) solo aparecen si se baja el Toffoli a compuertas universales; el algoritmo de Grover para \(N=8\) no necesita rotaciones de ángulo arbitrario.