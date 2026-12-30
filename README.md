# 2D Heat Conduction in a Square Plate

How close does a heated plate get to steady state in 20 minutes? This Python simulation tracks the temperature at 25,921 grid points and compares it with an independent steady-state solution. After 1,200 seconds, **every point is within 0.014 °C of its steady-state temperature**.

[Explore the notebook](calor_2d.ipynb) · [Read the technical report (PDF)](informe/conduccion-termica.pdf) · [Run locally](#run-locally)

![Temperature field on the left and center temperature over time on the right, approaching 55 °C](simulaciones/evolucion.gif)

The animation slows down the early stages of heating to show how the temperature gradients develop. The notebook, report, and animation labels are in Spanish.

## Physical model

The plate is 1 m square with a constant thermal diffusivity of 0.0014 m²/s. Its initial temperature ranges from 20 to 25 °C. Two thermostats hold the bottom edge at 30 °C and the right edge at 80 °C. The top and left edges are insulated.

At steady state, heat still flows from the right edge to the bottom. By symmetry, the center of the plate must reach **55 °C**. The simulation gives **54.993 °C** at the center after 20 minutes.

## Numerical implementation

- **Transient solver.** Forward Euler time stepping with centered finite differences in space. Numba compiles the nested loops, and reflected neighbors enforce zero heat flux at the insulated edges.
- **Steady-state solver.** SciPy solves the discrete Laplace equation as a sparse linear system with at most five nonzero entries per row.
- **Memory use.** Storing all 215,041 temperature fields on the finest grid in double precision would require 44.6 GB. The solver alternates between two NumPy arrays and saves the center temperature at every step, plus selected full fields for plotting.

## Numerical verification

The report covers grids with 21, 41, and 81 nodes per side. The notebook extends the study to 161 nodes per side.

| Check | Observation |
| --- | --- |
| Spatial convergence | At (0.2 m, 0.6 m), successive steady-state temperature differences fall from 0.000868 °C (41 → 81) to 0.000217 °C (81 → 161). This fourfold reduction agrees with second-order spatial accuracy. |
| Temporal convergence | Halving the time step twice on the 161 × 161 grid gives an observed order of 1.0001 at the center after 50 s, consistent with forward Euler. |
| Stability | On the finest grid at λ = 0.25, all nodes stay within 20–80 °C for 300 steps. At λ = 0.26, the first violation occurs at step 148. |

Here λ = αΔt/h², where α is thermal diffusivity, Δt is the time step, and h is the grid spacing. The main simulation uses λ = 0.20, below the stability limit of 0.25 for this square grid.

## Run locally

With Git and Python installed, run the following commands in an active virtual environment.

```bash
git clone https://github.com/code-elmer/calor-2D.git
cd calor-2D
python -m pip install -r requirements.txt
python -m jupyter lab calor_2d.ipynb
```

In JupyterLab, select **Run → Run All Cells**. The notebook checks the steady-state center temperature and the maximum difference across the plate. It writes four PNG figures and two GIF animations (`evolucion.gif` and `estabilidad.gif`) to the working directory.

**Elmer Velecela** · Physics, UNIE Universidad
