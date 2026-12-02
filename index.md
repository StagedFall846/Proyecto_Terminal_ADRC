---
layout: default
title: Inicio
nav_order: 1
description: "Evaluación de un sistema de control para robots manipuladores industriales de arquitectura cerrada para una interacción entorno-robot y humano-robot más segura."
---

# Evaluación de un sistema de control para robots manipuladores industriales de arquitectura cerrada para una interacción entorno-robot y humano-robot más segura

**Proyecto Terminal · Otoño 2026**  
**Universidad Iberoamericana Ciudad de México (IBERO CDMX)**

* **Autores:** Marco Alfonso Rodríguez Calixto, Estefanía Cruz Fragoso, Julio Antonio Caballero Mora, Mario Ramírez Neria, Rogelio de Jesís Portillo Vélez.

---

## Pregunta de Investigación

> ¿Cómo incrementar la seguridad en robots manipuladores industriales de arquitectura cerrada para lograr una interacción segura entorno-robot y humano-robot?

---

## Objetivo General

Evaluar un sistema de control externo para robots manipuladores industriales de arquitectura cerrada para una interacción entorno-robot y humano-robot más segura.

### Objetivos Específicos

1. **Identificar:** Investigar los diferentes tipos de sistemas de control que mejoran la seguridad y otros métodos de interacción humano-robot y ambiente-robot.
2. **Formular:** Formular el modelo cinemático y la estrategia de control cinemática perceptiva a perturbaciones para mejorar la seguridad en un robot.
3. **Integrar:** Integrar el esquema de control sobre una arquitectura de hardware y software abierto en un prototipo experimental.
4. **Pruebas y Validación:** Validar el comportamiento ante colisiones físicas mediante métricas objetivas.

---

## Justificación

El impulso hacia la **Industria 5.0** demanda ecosistemas manufactureros centrados en el ser humano, resilientes y sostenibles, donde la robótica colabore directamente con el operario en lugar de operar de forma aislada. 

En México existe un marco legal vigente con más de 25 años de antigüedad en robots industriales, mientras que las alternativas colaborativas comerciales (cobots) implican altos costos y mantienen arquitecturas cerradas. Ante este escenario, el presente trabajo propone una **estrategia de control cinemático externo** que mejora la seguridad de la interacción entre el robot, el humano y su entorno sin intervenir los lazos internos de torque o corriente.

---

## Estructura del Portafolio

El desarrollo del proyecto está organizado en los siguientes capítulos:

* **1. Contexto y Problemática** – Panorama global y nacional de robots industriales vs. cobots, costos ocultos de seguridad, evidencia de colisiones y marco normativo.
* **2. Marco y Metodología** – Alcances para Otoño 2026, fases metodológicas, marco teórico y comparativa de estrategias de seguridad (Impedancia, PFL, SSM vs. ADRC).
* **3. Formulación ADRC** – Modelo cinemático directo del manipulador de 2 GDL, matriz Jacobiana y diseño del Observador de Estado Extendido (ESO).
* **4. Hardware y Validación** – Arquitectura física en tiempo real (MATLAB/Simulink, NI SCB-68A, Quanser VoltPAQ-X2) y análisis de resultados experimentales.
* **5. Conclusiones y Referencias** – Hallazgos principales, líneas de trabajo futuro y bibliografía.

> **Instrucciones:** Utiliza el menú de navegación a la izquierda para explorar cada capítulo, revisar las formulaciones matemáticas y consultar las gráficas experimentales.
