# Lesson 2: Superposition aur measurement

## Simple baat
Superposition ka matlab hai qubit measurement se pehle kai states ka
combination hai. Measurement us combination ko ek result, 0 ya 1, mein badal
deti hai. Probability amplitude ke square se aati hai.

## Code
```python
from qiskit import QuantumCircuit
qc = QuantumCircuit(1, 1)
qc.h(0)
qc.measure(0, 0)
print(qc)
```
1000 shots par lagbhag aadha 0 aur aadha 1 aayega.

## Common mistakes
- Ek shot ko poora jawab samajhna.
- Measurement ke baad superposition baqi samajhna.

## Practice
1. H ke baad Z gate lagain, probability badlay gi ya nahi?
2. 100 shots aur 10000 shots ke result mein farq kyun hoga?
