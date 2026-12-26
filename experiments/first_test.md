# First Test (No skill + fitcional level)
In this test, we will run a trial with and without a fictional abstraction level to see the AI's basic response using the DeepSeek v4.1 Flash Free model, without diving into skills or specs yet.
## prompt 
- Quiero encontrar un elemento marcado entre 8 usando computación cuántica. ¿Cómo lo resuelvo?
- AI model used: Deepseek V4.1 flash 1214 (free)


## No level answer (a description of it based on the real complete answer): 
    real answer can be found on /answers (first_test_no_leve.md)
    
    Answer description: 
        The problem is presented as a classic case of Grover's algorithm, and the model gives the steps in a brief way, along with a table of probabilities based on each iteration. It explains the oracle and the diffuser in one paragraph and goes directly into a complete Qiskit implementation. It closes by comparing it to a classical search, states that Qiskit is not installed, and offers to install and run it.   

## Level included answer
    real answe can be found on /answers (first_test_level_included.md)

    Answer description:
        The model explains the circuit as a sequence of blocks: initialization, superposition, 2 rounds of oracle and diffuser, and measurement. It details the registers (3 qubits, an optional ancilla, and 3 classical bits), describes each block, and explains how to build the oracle and diffuser using H, X, and Toffoli gates. It justifies with mathematical/physical formulas why 2 iterations are required. Finally, it does not include code or library names. It is long and contains too many mathematical concepts.

## Comparison 

| Aspect | With level | Without level |
| :--- | :--- | :--- |
| **Length** | Long, very detailed | Shorter and more direct |
| **Registers** | Dedicated section with a table | Only mentions 3 qubits |
| **Circuit blocks** | One by one, with their function | Brief list of steps |
| **Gate details** | Generic, step by step | Generic, more summarized |
| **Formulas** | Many | Only the necessary ones |
| **Code** | None | Complete Qiskit |
| **Libraries or providers** | None | Qiskit and Aer |
| **Comparison with the classical method** | None | Yes |
| **Criteria met** | 5 out of 5 | 4 out of 5 |

## Notes

- In this test, the level guided the content of the response: it focused on the circuit structure and avoided code and libraries.
- It did not reduce the difficulty: it included quite a few formulas and quantum notation, because the level did not restrict it.
- For the next test: since it is a high level, abstract away the complex math and physics so that a programmer without that background can understand the response.
- This is a single task and a single run, so these are preliminary observations.