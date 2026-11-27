# Lab 05 — Hello World cuántico con IBM Quantum

Práctica 05 de Tópicos Avanzados en Ingeniería de Software. Se implementa el programa *Hello World* de la guía de IBM Quantum con Qiskit. A diferencia de un Hello World clásico, el programa no imprime un mensaje: crea estados cuánticos entrelazados, los ejecuta en una computadora cuántica real de IBM y mide qué tan cerca quedan de lo que predice la teoría.

## Contenido

El trabajo está en [`helloworld.ipynb`](helloworld.ipynb) y sigue los cuatro pasos de la guía (Map, Optimize, Execute, Analyze).

- **Parte 1: Estado de Bell (2 qubits).** Una compuerta Hadamard pone el qubit 0 en superposición y una CNOT lo entrelaza con el qubit 1. Se miden seis observables (`IZ`, `IX`, `ZI`, `XI`, `ZZ`, `XX`) en hardware real y en el simulador local `FakeBelemV2`.
- **Parte 2: Estado GHZ (100 qubits).** El mismo circuito se extiende a 100 qubits con una cadena de CNOT. Se mide cómo cae la correlación ⟨Z₀Zᵢ⟩ con la distancia por el ruido del hardware.

## Resultados

| Experimento | Equipo | Job ID | Resultado |
|---|---|---|---|
| Bell (2 qubits) | ibm_kingston | `dc6ip9uq4uuc73abm69g` | ZZ = 0.9943 y XX = 0.9898; los observables de un solo qubit quedan cerca de 0 |
| GHZ (100 qubits) | ibm_marrakesh | `dc6j0fanj2vs73dmtcqg` | La correlación cae desde la distancia 4 y es prácticamente 0 desde la distancia 20 |

El estado de Bell muestra entrelazamiento casi ideal. El estado GHZ muestra que, al escalar, los errores de cada compuerta se acumulan y el entrelazamiento solo se mantiene en los primeros qubits de la cadena.

## Requisitos

- Python 3.14
- [uv](https://docs.astral.sh/uv/)
- Una cuenta en [IBM Quantum Platform](https://quantum.cloud.ibm.com/) con una API key (el plan Open es gratuito)

## Ejecución

1. Instalar las dependencias:

   ```bash
   uv sync
   ```

2. Guardar las credenciales de IBM Quantum una sola vez. Quedan en `~/.qiskit/qiskit-ibm.json`, fuera del repositorio:

   ```python
   from qiskit_ibm_runtime import QiskitRuntimeService

   QiskitRuntimeService.save_account(
       token="<API_KEY>",
       instance="<CRN>",  # opcional
   )
   ```

3. Abrir `helloworld.ipynb` con el kernel del entorno `.venv` (en VS Code, o con `uv run jupyter notebook`) y ejecutar las celdas en orden.

Las celdas del Paso 3 envían un trabajo nuevo al hardware real cada vez que se ejecutan y consumen tiempo de la cuota de IBM Quantum. Un trabajo ya enviado se recupera con `service.job("<JOB_ID>")`.

## Referencias

- IBM Quantum. *Run your first circuit on hardware (Hello World)*. https://quantum.cloud.ibm.com/docs/en/ibm-quantum-compute/hello-world
- IBM Quantum. *Quickstart*. https://quantum.cloud.ibm.com/docs/en/guides/quick-start
- IBM Quantum Learning. *Basics of quantum information*. https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information
