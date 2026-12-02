---
layout: default
title: 1. Contexto y Problemática
nav_order: 2
has_children: true
---

# 1. Contexto y Problemática

## Panorama de la Robótica Industrial

A nivel mundial operan **4.66 millones de robots industriales**, con **541,302 nuevas instalaciones anuales** (IFR, 2024). A pesar de su eficiencia en líneas automatizadas, presentan limitaciones críticas para operar cerca de las personas:

* **Costo promedio:** ~$613.9k – $709.4k MXN por unidad base.
* **Sin detección de impacto:** Continúan su trayectoria ante colisiones con objetos o humanos.
* **Operación en celdas cerradas:** Exigen jaulas físicas y sensores perimetrales bajo normativas como **ISO 10218-1/2**, **ANSI/RIA R15.06** y **NOM-004-STPS-1999**.
* **Arquitectura cerrada:** Los fabricantes restringen el acceso de bajo nivel (corriente/torque) por garantía y seguridad comercial, limitando la interfaz externa únicamente a comandos cinemáticos (posición y velocidad).

---

## Robots Colaborativos (Cobots)

Con **64,542 cobots instalados al año**, estos sistemas surgieron para habilitar la interacción humano-robot y entorno-robot mediante detección de fuerza y frenado inmediato al superar umbrales de impacto (ISO/TS 15066). Sin embargo, enfrentan tres barreras importantes:

* **Costo elevado:** Entre ~$653 mil y $1.17 millones MXN (casi el doble de inversión que un brazo industrial equivalente).
* **Arquitectura cerrada:** También bloquean el acceso directo a corriente, voltaje y torque, permitiendo únicamente comandos cinemáticos.
* **Dependencia de modelos dinámicos:** Implementar estrategias avanzadas de interacción segura exige conocer parámetros exactos (fricción, inercias, masas) que rara vez están disponibles o cambian según la tarea.

---

## Costo Oculto de Seguridad (Celda Individual)

En México se instalan **5,832 robots industriales al año** (concentrados principalmente en armadoras). Integrar un manipulador industrial usado en una celda segura dispara la inversión inicial debido al equipamiento perimetral obligatorio:

| Concepto de inversión (Celda individual) | Costo estimado (USD sin IVA) | Equivalente aprox. (MXN) |
| :--- | :--- | :--- |
| Brazo industrial usado (ABB, KUKA, FANUC) | $10,000 – $30,000 USD | $200k – $600k MXN |
| Reja perimetral $2 \times 2\text{ m}$ + base + ing. mecánica (KUKA) | $19,237.47 USD | ~$365k MXN |
| Sensores electrónicos y control (cortinas, escáner, paro) | $5,000 – $15,000 USD | ~$95k – $285k MXN |
| **Total celda segura (Robot usado + seguridad física)** | **$34,237 – $64,237 USD** | **$660k – $1.25M MXN** |
