# Lesson 3: Entanglement aur Bell state

## Simple baat
Entanglement mein do qubits is tarah jud jatay hain ke un ke results alag
alag nahi, ek saath samajh aatay hain. Bell state is ki sab se mashhoor misaal hai.

## Code
```python
from qiskit import QuantumCircuit
qc = QuantumCircuit(2, 2)
qc.h(0)
qc.cx(0, 1)
qc.measure([0, 1], [0, 1])
print(qc)
```
Expected counts: sirf 00 aur 11, lagbhag aadha aadha. 01 aur 10 nahi aana chahiye.

## Common mistakes
- CNOT ki direction ulta lagana.
- Classical correlation aur entanglement ko ek samajhna.

## Practice
1. Dusri Bell state banain jahan results 01 aur 10 aain.
2. Teen qubits ki GHZ state banain.
