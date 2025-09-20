# Aprendizaje por Refuerzo: Implementación de SARSA en un Entorno Personalizado

Este proyecto corresponde al segundo entregable de la asignatura **Ampliación de Inteligencia Artificial (curso 24-25)**.  
El objetivo es implementar algoritmos de **aprendizaje por refuerzo** en un entorno definido mediante **Gymnasium**, con el fin de comprender de manera práctica los conceptos de políticas, valores Q y exploración-explotación.

## Contenido del proyecto
- Implementación de un **entorno personalizado** (`CuadriculaEnv`) en Gymnasium.  
- Desarrollo de un **agente SARSA** para aprender políticas óptimas en dicho entorno.  
- Entrenamiento del agente y representación de la política aprendida.
- Mismo proceso para un agente **Q-Learning**
- Desarrollo de un constructor para generar la clase cuadrícula de gymnasium de forma genérica.

## Resultados
- El agente logra **aprender una política estable** que conduce al estado objetivo maximizando recompensas y evitando estados negativos.  
- La representación de la política muestra el camino más eficiente en la cuadrícula hacia la meta positiva, demostrando la correcta convergencia del algoritmo.
- Posibilidad de utilizar los agentes en cualquier cuadrícula creada con el constructor desarrollado.

## Tecnologías utilizadas
- **Python 3**  
- **Gymnasium**  
- **NumPy**  
- **tqdm**  

## Ejecución
El proyecto está desarrollado en un **Jupyter Notebook** (`aprendizaje_refuerzo.ipynb`).  
Para ejecutarlo:

```bash
pip install gymnasium numpy tqdm
jupyter notebook "aprendizaje_refuerzo.ipynb"
```
