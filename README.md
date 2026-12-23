# Four-Qubit-Quantum-Random-Number-Generator
A beginner-level quantum random number generator using four qubits, Hadamard gates, Qiskit and the Qiskit Aer simulator.

# Four-Qubit Quantum Random Number Generator Using Qiskit

## Project Overview
This is a beginner-level Quantum Computing project that demonstrates a four-qubit Quantum Random Number Generator (QRNG) using Python, Qiskit and the Qiskit Aer simulator.

The project uses Hadamard gates to place four qubits into an equal superposition state. After measurement, the resulting four-bit binary outcomes are converted into decimal numbers ranging from 0 to 15.

## Objectives
- Understand qubits, superposition, Hadamard gates and quantum measurement.
- Design and execute a four-qubit quantum circuit.
- Generate and analyse simulated measurement outcomes.
- Study the distribution of all 16 possible outcomes.
- Validate generated numbers and perform statistical analysis.

## Technologies Used
- Python
- Qiskit
- Qiskit Aer
- NumPy
- Matplotlib
- Pandas
- SciPy
- Google Colab

## Methodology
1. Set up the Python environment and required libraries.
2. Design a single-qubit circuit using a Hadamard gate.
3. Extend the circuit to four qubits.
4. Apply Hadamard gates to all four qubits.
5. Measure the qubits using the Qiskit Aer simulator.
6. Execute 10,000 measurement shots.
7. Convert binary outcomes into decimal values.
8. Analyse frequencies and visualise the results.
9. Perform range validation and a chi-square goodness-of-fit test.

## Experimental Results
- Number of qubits: 4
- Simulation shots: 10,000
- Possible outcomes: 16
- Expected frequency per outcome: 625
- Observed frequency range: 573–680
- Chi-square statistic: 20.3104
- Degrees of freedom: 15
- p-value: 0.1603
- Significance level: 0.05

The test failed to reject the null hypothesis of a uniform distribution. This means that no statistically significant deviation from uniformity was detected in this simulation.

## Repository Contents
- `Four_Qubit_Quantum_Random_Number_Generator.ipynb` — Jupyter notebook containing the project implementation and experiments.
- `quantum_random_results.csv` — Experimental measurement frequencies and statistical data.

## How to Run
1. Open the `.ipynb` notebook using Google Colab or Jupyter Notebook.
2. Install the required libraries using the installation cell.
3. Execute the notebook cells in sequence.
4. Observe the circuit, measurement counts, visualisations and statistical analysis.

## Limitations
This project uses the Qiskit Aer classical simulator and does not demonstrate measurements on physical quantum hardware. The four qubits are independently prepared and are not entangled. Therefore, the results should not be interpreted as proof of physical quantum randomness or cryptographic security.

## Future Scope
- Execute the circuit on real IBM Quantum hardware.
- Compare simulator and hardware measurement distributions.
- Investigate quantum noise and measurement errors.
- Explore larger quantum circuits and potential QRNG applications.

## References
- [IBM Quantum Documentation](https://qiskit.qotlabs.org/docs)
- [Qiskit Aer](https://github.com/Qiskit/qiskit-aer)
- [SciPy Chi-Square Test](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.chisquare.html)
- [Google Colab](https://colab.research.google.com/)

## Acknowledgement
AI tools were used for conceptual explanations, debugging assistance and documentation guidance. The project implementation, execution and result analysis were carried out as an individual learning project.
