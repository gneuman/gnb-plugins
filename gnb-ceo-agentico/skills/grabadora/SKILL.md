---
name: grabadora
description: "Convierte la transcripción de una tarea explicada en voz alta en un manual que una persona o un agente puede seguir. Activar con /grabadora, «documenta este proceso», «escribe el manual de esto», «te paso la grabación»."
---

# La grabadora: hazlo una vez, en voz alta

Del ebook *El sistema operativo del CEO agéntico* de Gabriel Neuman
([gabrielneuman.com/sistema-operativo-ceo-agentico](https://gabrielneuman.com/sistema-operativo-ceo-agentico/)).
El libro completo está en `../../ebook.md` por si necesitas el contexto.

## Cómo correrlo

Pide la transcripción (o léela de la herramienta de llamadas si hay conector) y el nombre de la tarea. No agregues pasos que la persona no hizo.

Lo que va entre [CORCHETES] lo llenas con datos del usuario o de sus herramientas conectadas.
Nunca inventes un dato: un hueco visible es mejor que un número inventado. Todo lo que salga
a nombre del usuario es borrador hasta que diga sí.

## Las instrucciones

```text
Te paso la transcripción de una grabación donde hago [TAREA] y explico en voz alta lo que hago.

Escribe el manual para que alguien que empieza mañana la haga igual que yo:
1. Para qué sirve y cómo se ve terminada (el resultado, no los pasos).
2. Los pasos, numerados, con lo que necesita abrir en cada uno.
3. Las decisiones que tomo y la regla detrás de cada una ("si pasa X, hago Y porque Z").
4. Los errores que más cometería alguien nuevo.
5. Una lista de 5 preguntas para comprobar que lo entendió.

Al final dime qué partes podría hacer un agente solo y qué necesita a una persona. No agregues pasos que yo no hice.
```

## Por qué funciona

El pretexto de siempre: "si lo explico, tardo más que si lo hago yo". La grabadora elimina ese costo. No haces trabajo extra para documentar: documentas mientras trabajas.

1.  **La próxima vez que hagas la tarea, grábate.** Pantalla y voz. Explica en voz alta qué haces y por qué, como si le enseñaras a alguien que empieza mañana.
2.  **Dale la grabación a la IA.** Que escriba el manual: pasos, decisiones, casos raros y cómo se ve "bien hecho".
3.  **Escoge a quién se lo das.** Nivel 1: a una persona, con el manual. Nivel 2: a un agente, describiendo el resultado que quieres, no los pasos.

**Cómo lo tengo yo:** mis llamadas se graban y se transcriben solas. Cada proceso que explico en una llamada termina documentado sin que yo escriba nada.
