---
layout: default
title: 4.2 Resultados y Gráficas
parent: 4. Hardware y Validación
nav_order: 2
---

# 4.2 Resultados Experimentales y Análisis Gráfico

## 1. Seguimiento de Trayectoria Cartesiana ($X\text{-}Y$)

El efector final completa el recorrido rectangular deseado de $90\text{ s}$ a pesar de las colisiones aplicadas manualmente. En la evolución temporal de las coordenadas $x(t)$ y $y(t)$ se aprecian desviaciones breves durante los impactos (por ejemplo, en $t \approx 5\text{ s}$ y $t \approx 42\text{ s}$) seguidas de una recuperación estable hacia la referencia.

![Trayectoria en el espacio de trabajo]({{ '/assets/img/trayectoria_xy.png' | relative_url }})

![Posiciones cartesianas en X y Y]({{ '/assets/img/posiciones_cartesianas.png' | relative_url }})

---

## 2. Estimación de Estados y Perturbaciones mediante ESO

Las posiciones angulares estimadas ($\hat{q}_1, \hat{q}_2$) siguen fielmente las mediciones reales de los encoders ($q_1, q_2$) incluso durante las transiciones bruscas. En los tramos nominales, las perturbaciones estimadas ($\hat{\psi}_1, \hat{\psi}_2$) se mantienen acotadas cerca de cero y generan picos bien definidos únicamente en los instantes de contacto físico (alcanzando $\approx 2.5\text{ rad/s}$ en la articulación 2 alrededor de $t \approx 5\text{ s}$, además de impactos en $t = 30\text{ s}$, $42\text{ s}$ y $72\text{ s}$).

![Posiciones angulares reales vs observadas]({{ '/assets/img/posiciones_angulares.png' | relative_url }})

![Perturbaciones estimadas por el ESO]({{ '/assets/img/perturbaciones_eso.png' | relative_url }})

---

## 3. Error de Seguimiento y Señal de Control sin Saturación

En el error cartesiano ($e_x, e_y$) se distinguen los transitorios periódicos de $\pm 0.3\text{ m}$ propios del cambio instantáneo de vértice cada $20\text{ s}$, mientras que las acciones de control en voltaje ($u_1 \in [-0.4, 0.4]\text{ V}$ y $u_2 \in [-1.0, 0.5]\text{ V}$) reaccionan de forma proporcional a $\hat{\Psi}$ para cancelar la perturbación sin saturar los amplificadores.

![Error de seguimiento cartesiano]({{ '/assets/img/error_cartesiano.png' | relative_url }})

![Acción de control en voltaje]({{ '/assets/img/accion_control.png' | relative_url }})
