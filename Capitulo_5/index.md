---
layout: default
title: 5. Conclusiones y Referencias
nav_order: 6
has_children: true
---

# 5. Conclusiones y Referencias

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

---

## Referencias Bibliográficas

1. **Han, J.** (2009). *From PID to Active Disturbance Rejection Control*. IEEE Transactions on Industrial Electronics, 56(3), 900–906.
2. **Gao, Z.** (2003). *Scaling and Bandwidth-Parameterization Based Controller Tuning*. Proceedings of the American Control Conference (ACC), 4989–4996.
3. **International Organization for Standardization (ISO).** (2011). *ISO 10218-1/2: Robots and robotic devices — Safety requirements for industrial robots*.
4. **International Organization for Standardization (ISO).** (2016). *ISO/TS 15066: Robots and robotic devices — Collaborative robots*.
5. **International Federation of Robotics (IFR).** (2024). *World Robotics Report: Industrial Robots*.
6. **Secretaría del Trabajo y Previsión Social (STPS).** (1999). *NOM-004-STPS-1999: Sistemas de protección y dispositivos de seguridad en la maquinaria y equipo que se utilice en los centros de trabajo*.
7. **Rodríguez Calixto, M. A., Cruz Fragoso, E., Caballero Mora, J. A., Ramírez Neria, M., & Portillo Vélez, R. de J.** (2026). *Kinematic ADRC-Based Control Strategy for Safe Human-Robot and Environment-Robot Interaction*. IEEE Xplore (Document 11793518).
