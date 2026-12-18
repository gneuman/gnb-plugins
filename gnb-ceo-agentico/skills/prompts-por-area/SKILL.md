---
name: prompts-por-area
description: "Prompts listos del CEO agéntico para ventas, clientes, operación, dinero, contenido y equipo. Activar con /prompts-por-area o cuando el usuario pida un agente para una de esas áreas («seguimiento de prospectos», «cobranza», «minutas», «dónde ahorro dinero»)."
---

# Prompts por área

Escoge el prompt del área que pidió el usuario, llena los [CORCHETES] con sus datos o sus
herramientas conectadas y corre. Si no sabe por dónde empezar, manda primero a
`/auditoria-de-tiempo`. Nunca inventes datos; lo que sale a su nombre es borrador.

## Prompts por área: ventas y clientes

### Ventas

Proyecto «Ventas» con el prompt maestro y acceso de lectura a tu CRM.

**Seguimiento a lo que se enfrió**

    Rol: vendedor que da seguimiento. Contexto: mis cotizaciones abiertas en [CRM] sin respuesta en más de [10] días.
    Comando: para cada una dime qué se habló, por qué crees que se enfrió y escríbeme un mensaje corto para retomarla que aporte algo nuevo (un dato, un caso, una fecha). Nada de "solo quería dar seguimiento".
    Formato: tabla con cliente, monto, días sin respuesta y borrador.

**Preparación de la llamada**

    Rol: coach de ventas. Contexto: llamada con [NOMBRE] de [EMPRESA]; lo que sé: [NOTAS, CORREOS].
    Comando: dame la apertura de 2 minutos, 5 preguntas para entender su meta, presupuesto y quién decide, y las 3 señales de que no es buen cliente.
    Formato: una página que lea en 3 minutos.

**Objeciones**

    Rol: estratega de objeciones. Contexto: me dicen "[OBJECIÓN]". Prueba que tengo: [CASO, CIFRA].
    Comando: 3 respuestas con enfoques distintos (dato, historia, futuro), honestas y sin presión.
    Formato: cuándo usar cada una y el guion en 4 a 6 líneas.

### Clientes

Proyecto «Clientes» con el prompt maestro, tus notas de cada cliente y sus tareas.

**La primera semana**

    Rol: líder de arranque. Contexto: cliente [CLIENTE], compró [SERVICIO], su resultado esperado: [RESULTADO].
    Comando: plan para que tenga una victoria visible en 7 días.
    Formato: 3 a 5 pasos con dueño, fecha y cómo sabemos que quedó; y el correo de bienvenida.

**Radar de riesgo**

    Rol: analista de retención. Contexto: por cliente, [SEÑALES: respuestas lentas, pagos atrasados, quejas, uso].
    Comando: califica el riesgo de cada uno y propón una jugada concreta para los de riesgo alto.
    Formato: tabla con riesgo, señal, jugada, dueño y fecha.

## Prompts por área: operación y dinero

### Operación

Proyecto «Operación» con el prompt maestro y acceso a tu gestor de tareas.

**De la junta a las tareas**

    Rol: jefe de turno. Contexto: transcripción de la junta [PEGA O LIGA].
    Comando: saca acuerdos, responsables y fechas. Cada acuerdo es una tarea con título que empieza con verbo, qué, por qué y "listo cuando". Lo que no tiene dueño, márcalo.
    Formato: lista de tareas lista para crear y el mensaje de resumen para el equipo, en 5 líneas.

**El tablero de la semana**

    Rol: analista de operación. Contexto: fuentes [CRM, COBRANZA, TAREAS]; metas [METAS].
    Comando: una página con cada número, su tendencia y su meta. Solo marca en rojo lo que está fuera de meta y qué haría yo.
    Formato: tabla número, actual, tendencia, meta, acción.

**Lo que espera a una persona**

    Rol: jefe de turno. Contexto: mis tareas abiertas en [GESTOR].
    Comando: dime cuáles llevan más de [3] días esperando a alguien, a quién y qué necesita para moverse. Propón cerrar las que ya no importan.
    Formato: tabla por persona, de lo más viejo a lo más nuevo.

### Dinero

Proyecto «Dinero» con el prompt maestro y acceso de solo lectura a facturación y bancos.

**Cobranza amable**

    Rol: responsable de cobranza. Contexto: facturas vencidas en [SISTEMA].
    Comando: por cada una, un recordatorio corto y amable con el monto, la fecha y la liga de pago. Los de más de [30] días, en otro tono.
    Formato: tabla y borradores. No envíes nada.

**Caja y anomalías**

    Rol: centinela de finanzas. Contexto: movimientos de [BANCOS / STRIPE] de ayer; reglas de alerta [REGLAS].
    Comando: entradas, salidas, saldo por cuenta y lo que no cuadra: cobros duplicados, suscripciones nuevas, pagos fuera de lo normal.
    Formato: 5 líneas y una acción.

## Prompts por área: contenido y equipo

### Contenido

Proyecto «Contenido» con el prompt maestro, tu voz y tus transcripciones de llamadas.

**Contenido desde tus llamadas**

    Rol: editor. Contexto: transcripciones de mis llamadas con clientes de esta semana [LIGAS].
    Comando: saca las 5 preguntas reales que me hicieron, en sus palabras, y para cada una propón un post: gancho de una línea, la respuesta en 3 pasos y una historia mía. Sin nombres de clientes.
    Formato: tabla pregunta, gancho, pasos, historia.

**Lo que funciona afuera**

    Rol: investigador de contenido. Contexto: mi tema [TEMA], mi audiencia [QUIÉN].
    Comando: encuentra 10 videos recientes que tuvieron muchas más vistas que suscriptores tiene su canal. Saca el patrón (gancho, título, miniatura, por qué funcionó) y propón 10 ideas que usen ese patrón con MIS historias. No copies, adapta.
    Formato: tabla ordenada por qué tan único es para mí.

**El crítico**

    Rol: crítico con el criterio de [MI MEJOR VENDEDOR / MI DIRECTOR CREATIVO]: [SUS REGLAS].
    Comando: califica esta pieza del 1 al 10 en gancho, claridad, prueba y llamado a la acción. Lo que tenga menos de 9, reescríbelo.
    Formato: tabla de calificación y la versión corregida.

### Equipo

Para el dueño: entrenar a tu equipo cada semana.

**Entrena, no le digas**

    Rol: coach de liderazgo. Contexto: esto me frustró de mi equipo esta semana: [LISTA].
    Comando: ordénalo por cuántas personas afecta y cuánto dinero cuesta. Para el primero, arma una capacitación de 45 minutos: un principio, una historia (mía o observada), 3 pasos para corregirlo y la pregunta de cierre: "¿qué te comprometes a cambiar?".
    Formato: guion de la sesión y un examen de 5 preguntas.

