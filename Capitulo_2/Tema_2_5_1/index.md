---
layout: default
title: 2.1 Estrategias de Seguridad
parent: 2. Marco y Metodología
nav_order: 1
---

# 2.1 Fundamentos y Estrategias de Seguridad

## Ejes del Marco Teórico

El sustento teórico del proyecto abarca cuatro áreas fundamentales:

* **Seguridad funcional y normativa (ISO 10218 / ISO/TS 15066):** Aislamiento físico frente a modos colaborativos e interacción segura humano-robot (HRI) y ambiente-robot (ERI).
* **Control seguro basado en interacción:** Impedancia, admitancia, Limitación de Potencia y Fuerza (PFL), Separación por Velocidad y Distancia (SSM) y modulación del comportamiento mecánico ante contacto.
* **Arquitecturas cerradas en controladores comerciales:** Restricción de acceso a lazos internos de par/corriente y limitación a interfaces de control cinemático externo.
* **Estimación de perturbaciones sin sensores adicionales:** Observadores de estado extendido (ESO) para inferir fuerzas externas y dinámicas no modeladas en tiempo real.

---

## Comparativa de Estrategias de Seguridad

Al evaluar las arquitecturas existentes frente a la restricción de los controladores industriales comerciales (sin acceso a torque ni sensores externos adicionales), se observa la ventaja del enfoque propuesto:

| Estrategia | Requisitos de Hardware | Requisitos y Limitaciones de Control |
| :--- | :--- | :--- |
| **Impedancia / Admitancia** | Sensores F/T en muñeca o torque articular | Exige parámetros de bajo nivel e incertidumbre de dinámica externa para modelado dinámico. |
| **PFL (ISO/TS 15066)** | Sensores integrados de fábrica | Control de límite de velocidad y potencia enfocado exclusivamente a cobots. |
| **SSM (Proximidad)** | Cámaras 3D / Escáneres láser externos | Control mediante entradas digitales externas de paro o reducción de velocidad. |
| **ADRC Tradicional** | Sin sensores de fuerza adicionales | Elimina la necesidad de modelado dinámico, pero requiere acceso a parámetros de bajo nivel (torque/corriente). |
| **ADRC Cinemático (Propuesta)** | **Sin sensores adicionales (solo encoders)** | **Opera directamente sobre la consigna cinemática externa sin modificar la arquitectura interna del controlador.** |
