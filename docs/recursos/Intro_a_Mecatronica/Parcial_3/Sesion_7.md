---
titulo: "Sesión 7 — Contol PID 101"
fecha: 2026-10-23
autor: "María Fernanda Muñoz Muñiz"
equipo: "Fernanda Muñoz y Mario Osorio"
estado: borrador #borrador | completa 
---

# Sesión 7 — Control PID 101

## Qué debía lograr hoy


- [✅] Comprender el funcionamiento del controlador PID
- [✅] Identificar la función de sus tres componentes (proporcional, integral y derivativo) 
- [✅] Aprender cómo se aplican para controlar sistemas mediante Arduino
- [✅] Aprender de los calculos de error a base de el teorema de pitagoras y el calculo de la velocidad angular
 
## Qué usé

- Teorema de pitagora
- Formula de DIP

## Qué hice y qué pasó (evidencia)

![teoria](../../imgs/pract7.jpeg)

| Componente | Aporta | Si no se realiza bien causa | 
|:---:|:---:|:---:|
| **P** | Rapidez, reacción directa al error | Oscilaciones, posible inestabilidad |
| **I** | Elimina error permanente | Muy lento, mucho overshoot, integrador saturado |
| **D** |Suaviza, "frena" el movimiento  | Muy sensible al ruido, respuesta nerviosa | 

## Qué falló y cómo lo resolví

- **Síntoma:** Los calculos se me hicieron un poco confusos al momento de integrar Kp, Ki y Kd
- **Cómo lo encontré:** Al momento de que el profesor explicaba la forma de integrarlos no le encontraba mucho sentido
- **Solución:** Me explicaron que son valores que se designan al tanteo asi que obtienen con prueba y error

## Qué aprendí
Aprendi que al momento de programar algo para que actue por su propia cuenta, se tiene que tomar siempre en cuenta el error que inevitablemente va a cometer, para poder realizar calculos de antemano para que el codigo por su cuenta corrija los errores al momento de suceder

## Siguiente paso
Aplicar toda esta teoria a un codigo para hacer que el carrito funcione por si solo