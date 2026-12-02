---
layout: default
title: 5. Conclusiones y Referencias
nav_order: 6
has_children: true
---

# 5. Conclusiones y Trabajo Futuro

## Conclusiones Principales

* **Viabilidad en arquitecturas cerradas:** El control cinemático basado en ADRC permite dotar a manipuladores industriales convencionales de percepción ante colisiones operando exclusivamente sobre consignas de velocidad externa, sin intervenir lazos internos de corriente o torque.
* **Eliminación de sensores adicionales:** El Observador de Estado Extendido (ESO) estima en tiempo real las perturbaciones externas causadas por contactos físicos utilizando únicamente la retroalimentación de los encoders articulares.
* **Alternativa económica frente a cobots:** La estrategia propuesta reduce la brecha de costo y complejidad frente a celdas robotizadas tradicionales con barreras físicas perimetrales o robots colaborativos comerciales, alineándose con los principios de seguridad centrada en el ser humano de la Industria 5.0.
* **Validación experimental:** La implementación en tiempo real sobre el prototipo planar de 2 GDL (MATLAB/Simulink, NI SCB-68A y Quanser VoltPAQ-X2) demuestra detección oportuna de impactos y recuperación estable de la trayectoria.

---

## Trabajo Futuro

* **Escalamiento a manipuladores industriales de 6 GDL:** Extender la formulación cinemática y el observador ESO a brazos antropomórficos comerciales mediante sus interfaces externas de movimiento en tiempo real.
* **Estrategias de reacción poscolisión:** Integrar rutinas de retroceso suave o modo de complacencia activa una vez que la norma de la perturbación estimada $\|\hat{z}_2\|$ supera el umbral de seguridad.
* **Evaluación bajo criterios ISO/TS 15066:** Medir fuerzas y presiones de contacto con celdas de carga calibradas para certificar el cumplimiento de límites biomecánicos en interacción humano-robot (HRI).
