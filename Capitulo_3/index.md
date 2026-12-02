---
layout: default
title: 3. Formulación ADRC
nav_order: 4
has_children: true
---

# 3. Formulación Matemática ADRC

## Cinemática Directa del Manipulador Planar (2 GDL)

Para un robot manipulador planar de 2 grados de libertad con longitudes de eslabón $l_1$ y $l_2$ y coordenadas articulares $q = [q_1, q_2]^T$, la posición cartesiana del efector final $x = [x_1, x_2]^T$ en el plano está dada por:

$$x_1 = l_1 \cos(q_1) + l_2 \cos(q_1 + q_2)$$

$$x_2 = l_1 \sin(q_1) + l_2 \sin(q_1 + q_2)$$

---

## Cinemática Diferencial y Matriz Jacobiana

Derivando respecto al tiempo se obtiene la relación entre las velocidades articulares $\dot{q}$ y la velocidad cartesiana del efector final $\dot{x}$:

$$\dot{x} = J(q)\,\dot{q}$$

Donde la matriz Jacobiana analítica $J(q) \in \mathbb{R}^{2 \times 2}$ se define como:

$$J(q) = \begin{bmatrix} -l_1 \sin(q_1) - l_2 \sin(q_1 + q_2) & -l_2 \sin(q_1 + q_2) \\ l_1 \cos(q_1) + l_2 \cos(q_1 + q_2) & l_2 \cos(q_1 + q_2) \end{bmatrix}$$

### Cinemática Inversa Diferencial

Fuera de configuraciones singulares ($\det(J(q)) \neq 0$), el comando de velocidad articular requerido para seguir una velocidad cartesiana deseada $u$ se calcula mediante:

$$\dot{q}_{\text{ref}} = J^{-1}(q)\,u$$
