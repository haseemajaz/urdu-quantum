# Lesson 4: Grover search

## Simple baat
Phone book mein bina tartib ke naam dhoondhna classical computer ko average
aadhi list check karni parti hai. Grover algorithm quantum amplitude ko is
tarah ghumata hai ke sahi jawab ki probability barh jati hai.

## Code ka khaka
```python
from qiskit import QuantumCircuit
qc = QuantumCircuit(2, 2)
qc.h([0, 1])
# oracle: sahi state ko mark karain
# diffusion: marked state ki amplitude barhain
qc.measure([0, 1], [0, 1])
print(qc)
```
Poora Grover circuit exercise ke tor par khud mukammal karain.

## Common mistakes
- Grover ko har search ke liye magic samajhna.
- Oracle banana bhool jana, asal kaam wahi hai.

## Practice
1. 4 items mein se 1 item Grover se dhoondhain.
2. Iterations zyada karne se probability kyun girti hai?
