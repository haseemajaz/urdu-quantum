# Lesson 1: Qubit kya hai?

## Simple baat
Classical bit ya 0 hota hai ya 1. Qubit measurement se pehle 0 aur 1 dono ki
superposition mein ho sakta hai. Measurement karte hi result 0 ya 1 aa jata hai.

Coin ki misaal: table par rakha coin heads ya tails hai, yeh bit hai. Hawa mein
ghoomta coin dono taraf ka combination hai, yeh superposition ki misaal hai.
Coin girte hi ek result fix ho jata hai, yeh measurement hai.

## Code: pehla qubit
```python
from qiskit import QuantumCircuit

qc = QuantumCircuit(1, 1)
qc.h(0)              # Hadamard: qubit ko superposition mein dalo
qc.measure(0, 0)     # measurement: result 0 ya 1
print(qc)
```

## Expected result
Circuit print hoga. Agar aap isay simulator par 1000 dafa chalain to lagbhag
500 dafa 0 aur 500 dafa 1 aayega. Har dafa exact 500 nahi hoga, yahi quantum
probability hai.

## Common mistakes
- Measurement bhool jana, phir counts nahi miltay.
- Yeh samajhna ke qubit ek hi waqt mein 0 bhi hai aur 1 bhi, asal baat
  superposition aur probability ki hai.
- Ek run se result fix samajh lena, quantum results distribution mein aatay hain.

## Practice
1. Hadamard hata kar circuit chalain, result kya hoga?
2. Hadamard do dafa lagain, result kya hoga?
3. Qubit ko pehle X gate se 1 karain, phir Hadamard lagain.
