---
layout: default
title: 4.1 Protocolo y Pruebas
parent: 4. Hardware y Validación
nav_order: 1
---

# 4.1 Protocolo Experimental y Métricas

## Escenarios de Prueba

Para evaluar el desempeño del controlador cinemático aumentado con ADRC ($\omega_o = 50\text{ rad/s}$, $\zeta_o = 3$) frente a interacciones físicas no previstas, se diseñaron pruebas experimentales en espacio de tarea sobre el manipulador planar de 2 GDL ($L_1 = 0.2\text{ m}$, $L_2 = 0.18\text{ m}$):

* **Seguimiento nominal sin perturbación:** Evaluación de precisión en una trayectoria rectangular en el plano $XY$ durante $90\text{ s}$ con cambios de referencia en escalón cada $20\text{ s}$.
* **Interacción entorno-robot (ERI):** Contacto físico controlado contra un obstáculo o restricción mecánica en la trayectoria del efector final.
* **Interacción humano-robot (HRI):** Perturbación física manual aplicada directamente sobre los eslabones o el efector final durante el movimiento.

* **Video de demostración experimental (Material Suplementario):** [Ver prueba física de rechazo activo de perturbaciones (Zenodo)](https://doi.org/10.5281/zenodo.21515184){:target="_blank"}

---

## Métricas Objetivas de Evaluación

El comportamiento del sistema se cuantifica mediante cuatro indicadores clave:

1. **Error de seguimiento cartesiano ($e = X - X_d$):** Precisión del efector final antes, durante y después de la perturbación.
2. **Tiempo y sensibilidad de detección de colisión:** Capacidad del observador ESO ($\hat{\Psi}$) para identificar el instante de impacto superando el umbral nominal de ruido sin sensores de fuerza adicionales.
3. **Tiempo de recuperación y estabilización:** Intervalo requerido para amortiguar el transitorio y retomar la trayectoria tras liberar el contacto.
4. **Esfuerzo de control sin saturación:** Monitoreo del voltaje aplicado a los motores ($u_1, u_2$) para garantizar que la compensación activa opere dentro de los límites seguros de los actuadores.

---

## Resumen Cuantitativo de Desempeño

| Parámetro / Indicador | Resultado Experimental | Observación Técnica |
| :--- | :--- | :--- |
| **Duración de prueba y referencia** | $90\text{ s}$ (escalones cada $20\text{ s}$) | Trayectoria rectangular en espacio de tarea $XY$ |
| **Sintonización del observador (ESO)** | $\omega_o = 50\text{ rad/s}$, $\zeta_o = 3$ | Estimación rápida sin introducir *chattering* en estado estacionario |
| **Pico máximo de perturbación estimada** | $\approx 2.5\text{ rad/s}$ (Articulación 2 en $t \approx 5\text{ s}$) | Detección clara de impactos físicos también en $t = 30\text{ s}$, $42\text{ s}$ y $72\text{ s}$ |
| **Banda de voltaje Motor 1 ($u_1$)** | $[-0.4,\; 0.4]\text{ V}$ | Compensación activa sin saturación del actuador Phidgets 24 V |
| **Banda de voltaje Motor 2 ($u_2$)** | $[-1.0,\; 0.5]\text{ V}$ | Compensación activa sin saturación del actuador Pololu 12 V |
| **Comportamiento ante impacto** | Complaciente con recuperación autónoma | Absorbe la fuerza externa y retoma la trayectoria en segundos |
