---
layout: default
title: 4. Hardware y Validación
nav_order: 5
has_children: true
---

# 4. Plataforma Experimental y Arquitectura

## Arquitectura de Control en Tiempo Real

Para validar el esquema de control cinemático ADRC sin depender de acceso al lazo interno de corriente o torque, se integró una plataforma experimental abierta sobre un manipulador planar de 2 grados de libertad (2 GDL).

| Componente | Función en la Plataforma | Especificación Técnica |
| :--- | :--- | :--- |
| **Entorno de Control** | Ejecución en tiempo real de cinemática inversa diferencial y observador ESO | MATLAB / Simulink Real-Time |
| **Interfaz de Adquisición (DAQ)** | Lectura de encoders ópticos y envío de consignas analógicas de velocidad | Bloque conector National Instruments **NI SCB-68A** |
| **Etapa de Potencia** | Amplificación lineal de señales de control para los actuadores | Amplificador de potencia **Quanser VoltPAQ-X2** |
| **Planta Mecánica** | Manipulador planar articulado de 2 GDL | Motores DC con encoders incrementales integrados |

---

## Flujo de Señales en Lazo Cerrado

El esquema experimental opera exclusivamente con retroalimentación cinemática:

1. **Lectura articular:** Los encoders ópticos registran la posición angular $q = [q_1, q_2]^T$ en cada periodo de muestreo.
2. **Cinemática directa:** Se calcula la posición cartesiana actual del efector final $x = [x_1, x_2]^T$.
3. **Estimación ESO:** El Observador de Estado Extendido estima en tiempo real la perturbación agrupada $\hat{z}_2 = \hat{f}(t)$ a partir de la posición medida $x$ y la entrada previa $u$.
4. **Compensación y actuación:** La ley de control $u$ corrige la referencia cartesiana, se transforma mediante $J^{-1}(q)$ en velocidades articulares $\dot{q}_{\text{ref}}$ y se envía a través de la tarjeta NI SCB-68A hacia el amplificador Quanser VoltPAQ-X2.
