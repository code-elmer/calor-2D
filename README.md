# Simulación de la conducción del calor en 2D

¿Cuánto se acerca una placa a su régimen estacionario en 20 minutos? En una malla de **161 × 161 nodos**, la mayor diferencia entre la simulación transitoria y la solución estacionaria es de **0,01373 °C**. El centro alcanza 54,99314 °C, frente a los 55 °C que predice la simetría.

[Cuaderno de Python](calor_2d.ipynb) · [Informe técnico](informe/conduccion-termica.pdf)

![Evolución de la temperatura de la placa y curva de temperatura en el centro durante 1200 segundos](simulaciones/evolucion.gif)

## Modelo y cálculo

La placa mide 1 m de lado. Dos termostatos mantienen la base a 30 °C y el lado derecho a 80 °C. Los lados izquierdo y superior están aislados. El calor fluye del borde derecho hacia la base incluso cuando las temperaturas dejan de variar.

- **Evolución temporal.** Euler explícito y diferencias centrales en el espacio. Numba compila los bucles que actualizan los nodos en cada paso.
- **Régimen estacionario.** SciPy resuelve un sistema disperso de 25 921 ecuaciones para la malla fina. Cada fila tiene como máximo cinco coeficientes distintos de cero.
- **Memoria.** Almacenar los 215 041 estados completos en doble precisión ocuparía 44,6 GB. El cálculo alterna dos matrices y guarda la temperatura central en cada paso y los mapas seleccionados para la visualización.

## Verificación numérica

| Prueba | Resultado |
| --- | --- |
| Refinamiento espacial en régimen estacionario | En (0,2 m, 0,6 m), la diferencia entre mallas consecutivas baja de 0,000868 °C a 0,000217 °C al pasar de 41 → 81 a 81 → 161 nodos por lado. |
| Refinamiento temporal | Al reducir dos veces a la mitad el paso temporal, el orden observado en el centro a los 50 s es 1,0001 para 161 × 161 nodos. |
| Estabilidad de Euler | En la malla fina, con λ = 0,25 las temperaturas permanecen entre 20 y 80 °C durante los 300 pasos del ensayo. Con λ = 0,26, el primer valor fuera del intervalo aparece en el paso 148. |

El informe documenta el estudio original con 21, 41 y 81 nodos por lado. El cuaderno amplía el análisis a 161 nodos.

## Reproducir la simulación

Desde la raíz del proyecto, en un entorno virtual de Python, ejecuta

```bash
python -m pip install -r requirements.txt
python -m jupyter lab calor_2d.ipynb
```

Ejecuta todas las celdas en orden. El cuaderno genera cuatro figuras PNG y dos animaciones GIF en el directorio de trabajo. La animación de la portada muestra la evolución de la malla de 161 × 161 nodos.

**Elmer Velecela** · Grado en Física · UNIE Universidad
