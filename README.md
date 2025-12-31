# projectABC

## `two_body_energy.py`

1. Imports and constant
   ```
   import numpy as np
   G = 6.67430e-11
   ```
   - `numpy` handles math and vectors for position and velocity
   - `G` is the universal gravitational constant
  
2. Defines function
   ```
   def two_body_energy(m1, r1, v1, m2, r2, v2):
   ```
   - Inputs:
     - masses `m1`, `m2`
     - positions `r1`, `r2`
     - velocities `v1`, `v2`
   - Converts them to Numpy Arrays so we can use vector operations
   - **Total momentum:**

     $$\overrightarrow{P_cm} = m_1\overrightarrow{v_1}-m_2\overrightarrow{v_2}$$

   - **Kinetic energy of each object:**
  
     $$K_1=\frac{1}{2}m_1|\overrightarrow{v}_1|^2,~~K_2=\frac{1}{2}m_2|\overrightarrow{v}_2|^2$$

   - **Gravitational potential energy:**

     $$r = |\overrightarrow{r}_2-\overrightarrow{r}_1|$$

     $$U = -\frac{Gm_1m_2}{r}$$

   - Returns the momentum vector and the three energies.

3. Main program takes input
   - For each object, user enters mass, x and y position, and velocity components `vx`, `vy`
   - Creates two lists: `[x,y]` and `[vx, vy]`
   - Calls `two_body_energy` and prints:
      - Total momentum vector
      - Each kinetic energy
      - Gravitational potential energy
