---
layout: default
title: 4.1 Pruebas y Resultados
parent: 4. Hardware y Validación
nav_order: 1
---

# 4.1 Validación Experimental y Métricas

## Escenarios de Prueba

Para evaluar el desempeño del controlador cinemático ADRC frente a interacciones físicas no previstas, se diseñaron pruebas experimentales en espacio de tarea:

* **Seguimiento nominal sin perturbación:** Evaluación de precisión de trayectoria en el plano $XY$ bajo operación libre.
* **Interacción entorno-robot (ERI):** Contacto físico controlado contra un obstáculo rígido o semirrígido en la trayectoria del efector final.
* **Interacción humano-robot (HRI):** Perturbación manual aplicada directamente sobre los eslabones o el efector final durante el movimiento.

---

## Métricas Objetivas de Evaluación

El comportamiento del sistema se cuantifica mediante cuatro indicadores clave:

1. **Error de seguimiento cartesiano ($e = x_d - x$):** Precisión del efector final antes y después de la perturbación.
2. **Tiempo de detección de colisión:** Latencia desde el instante de impacto hasta que la norma de la perturbación estimada $\|\hat{z}_2\|$ supera el umbral nominal de ruido.
3. **Tiempo de recuperación y estabilización:** Intervalo requerido para amortiguar el transitorio tras liberar el contacto.
4. **Consistencia sin sensores externos:** Capacidad de percibir contactos físicos utilizando únicamente la lectura de los encoders articulares.

---

## Evidencia Gráfica y Resultados

*(Espacio reservado para integrar las gráficas exportadas de MATLAB/Simulink correspondientes a: seguimiento de trayectoria $X\text{-}Y$, evolución de la perturbación estimada $\hat{z}_2(t)$ ante impacto y comparación de error con/sin compensación ADRC).*
