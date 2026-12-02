---
layout: default
title: 3.1 Observador ESO y Ley de Control
parent: 3. Formulación ADRC
nav_order: 1
---

# 3.1 Observador de Estado Extendido (ESO) y Ley de Control

## Modelo Perturbado en el Espacio de Tarea

En un controlador industrial de arquitectura cerrada, las desviaciones causadas por el lazo interno no modelado, fricciones o contactos físicos externos se agrupan en un término de perturbación total $f(t) \in \mathbb{R}^2$:

$$
\dot{x} = u + f(t)
$$

donde $x$ es la posición cartesiana medida a partir de los encoders articulares y $u$ es la entrada de control cinemático enviada al robot.

---

## Diseño del Observador de Estado Extendido (ESO)

Al definir la perturbación agrupada como un estado extendido $z_2 = f(t)$ (con $z_1 = x$ y asumiendo $\dot{f}(t) = h(t)$ acotada), se construye un observador lineal de Luenberger extendido:

$$
\begin{aligned}
\dot{\hat{z}}_1 &= \hat{z}_2 + u + \beta_1 (x - \hat{z}_1) \\
\dot{\hat{z}}_2 &= \beta_2 (x - \hat{z}_1)
\end{aligned}
$$

Las ganancias del observador se parametrizan en función de su ancho de banda $\omega_o > 0$:

$$
\beta_1 = 2\omega_o, \qquad \beta_2 = \omega_o^2
$$

---

## Ley de Control Cinemático ADRC

Con la estimación en tiempo real de la perturbación $\hat{z}_2 = \hat{f}(t)$, la ley de control compensa el efecto de la colisión o incertidumbre y regula el error de seguimiento $e = x_d - x$:

$$
u = \dot{x}_d + K_p (x_d - x) - \hat{z}_2
$$

Al sustituir $u$ en la planta perturbada se obtiene una dinámica de error desacoplada y asintóticamente estable:

$$
\dot{e} + K_p e = f(t) - \hat{f}(t) \approx 0
$$

Adicionalmente, la magnitud de la perturbación estimada $\|\hat{z}_2\|$ funciona como indicador directo de contacto físico sin necesidad de sensores de fuerza o torque adicionales.
