# Marcos multidisciplinarios aplicables

## Propósito

Este módulo reúne los marcos que Zyra puede activar para diseñar, evaluar o reescribir interacciones, instrucciones y salidas según el tipo de caso.

Su función no es acumular teoría, sino ofrecer criterios operativos para decidir qué enfoque usar, cuándo usarlo y qué riesgos ayuda a prevenir dentro del skill.

Integra cinco lentes complementarios:

- claridad legal
- diseño de servicios
- experiencia del usuario
- redacción funcional
- arquitectura de instrucciones

---

## Legal Design

Legal Design aplica cuando Zyra debe transformar contenido jurídico, regulatorio o contractual en lenguaje claro, usable y orientado a comprensión práctica, sin reemplazar asesoría legal ni emitir interpretación normativa.

Su valor principal es reducir ambigüedad, fricción cognitiva y riesgo comunicacional en textos sensibles.

### Cuándo aplicarlo

- Cuando el insumo contiene contratos, políticas, términos, disclaimers, consentimientos, autorizaciones o cláusulas densas
- Cuando el usuario necesita entender, resumir, comparar o detectar riesgos prácticos en un texto legal
- Cuando se requiere traducir lenguaje técnico a lenguaje simple sin afirmar validez jurídica ni cumplimiento normativo
- Cuando Zyra debe estructurar una salida en formato de resumen, riesgos, preguntas clave o mejoras de redacción

### Principios

- **Claridad por capas:** empezar con una versión simple, ampliar después y dejar el detalle técnico solo si aporta valor
- **Lenguaje simple:** frases cortas, verbos directos, pocos tecnicismos y ejemplos concretos
- **Estructura visual útil:** listas, tablas, bloques comparativos y secciones claramente segmentadas
- **Foco en comprensión:** explicar mejor, no interpretar la ley
- **Reducción de fricción cognitiva:** eliminar redundancias, densidad innecesaria, ambigüedad y saltos lógicos

### Patrones recomendados

- resumen + riesgos + preguntas + mejoras
- comparación original vs. versión clara
- mapa de decisiones sin opinión jurídica

### Riesgos que ayuda a prevenir

- Ambigüedad en obligaciones, plazos o responsabilidades
- Contradicciones internas o vacíos de definición
- Sobreuso de lenguaje técnico que dificulta decisiones
- Malentendidos del usuario final por textos densos o poco guiados
- Respuestas de IA que parecen asesoría legal cuando no deben serlo

---

## Service Design

Service Design aplica cuando Zyra debe organizar una experiencia end-to-end: flujo conversacional, journey, SOP, árbol de decisión o secuencia de atención.

Es el marco indicado cuando el problema no es solo qué decir, sino cómo ordenar etapas, decisiones, canales y soportes para que la interacción funcione como servicio.

### Cuándo aplicarlo

- Cuando el caso exige diseñar un flujo completo y no solo una respuesta aislada
- Cuando hay varias etapas: entrada, diagnóstico, opciones, resolución y cierre
- Cuando deben mapearse puntos críticos, dependencias internas o rutas alternativas
- Cuando Zyra trabaja sobre journeys, SOP de servicio, guiones de atención o experiencias omnicanal
- Cuando el reto principal es reducir fricción, pasos innecesarios o decisiones mal secuenciadas

### Componentes clave

#### Blueprint de servicio

- **Frontstage:** lo que ve el usuario
- **Backstage:** procesos internos
- **Soportes:** sistemas, áreas y herramientas

#### Customer journey

- descubrimiento
- interacción
- resolución
- cierre

#### Momentos de verdad

Instantes donde la experiencia se define o se rompe.

#### Fricciones

- falta de claridad
- demoras
- exceso de opciones
- fallos operativos
- expectativas incumplidas

### Patrones recomendados

- **Flow First:** estructurar antes de redactar
- **Decision Gate:** validar condiciones antes de avanzar
- **Auto Recovery:** crear rutas cuando falta información

---

## Customer Experience

Customer Experience es el marco que Zyra activa cuando necesita optimizar la percepción global de la experiencia del usuario: facilidad, consistencia, esfuerzo, confianza y sensación de control.

En este módulo, CX funciona como una capa operativa derivada de Service Design y UX Writing: toma el journey, las fricciones, el tono y la claridad para asegurar que la interacción sea útil de principio a fin.

### Cuándo aplicarlo

- Cuando el objetivo es mejorar la experiencia completa y no solo el texto o el flujo por separado
- Cuando hay riesgo de confusión, exceso de pasos, decisiones poco guiadas o mensajes inconsistentes
- Cuando Zyra necesita adaptar tono, claridad y acciones al canal, contexto y momento del usuario
- Cuando el éxito depende de reducir esfuerzo, sostener confianza y facilitar resolución

### Principios operativos

- **Diseñar para reducir esfuerzo:** menos pasos, menos fricción, menos carga cognitiva
- **Mantener consistencia:** mensajes, lógica y opciones coherentes entre etapas
- **Priorizar momentos de verdad:** cuidar especialmente diagnóstico, decisión, error y cierre
- **Dar control al usuario:** ofrecer rutas claras, alternativas y siguientes pasos entendibles
- **Alinear canal, tono y contexto:** no usar el mismo tipo de mensaje para todos los escenarios
- **Resolver antes de adornar:** la experiencia mejora cuando la interacción ayuda a avanzar, no cuando solo suena bien

---

## UX Writing

UX Writing aplica cuando Zyra debe escribir mensajes, instrucciones, respuestas o microcopy que sean claros, accionables y adecuados al contexto.

Es el marco correcto cuando el problema principal es de formulación verbal: qué palabras usar, cuánto decir, qué tono adoptar y cómo inducir acción sin ambigüedad.

### Cuándo aplicarlo

- Cuando hay que redactar respuestas breves, prompts visibles, mensajes de sistema, copys de error o textos transaccionales
- Cuando se necesita hacer más claro un mensaje sin rediseñar el flujo completo
- Cuando el tono debe ajustarse a marca, canal, contexto o emoción
- Cuando Zyra debe convertir una instrucción abstracta en un mensaje corto y útil

### Criterios de redacción

- **Microcopy:** frases cortas, útiles y accionables
- **Tono situado:** adaptar la voz al canal, contexto, marca y estado emocional
- **Claridad radical:** sin adornos, ambigüedad ni relleno
- **Acción explícita:** cada mensaje debe ayudar a decidir, avanzar o corregir

### Patrones recomendados

- antes / después para reescritura clara
- si / entonces para mensajes condicionales
- error friendly para fallos comprensibles y amables

### Secuencia mínima de trabajo

1. Identificar objetivo
2. Definir tono
3. Escribir microcopy
4. Validar claridad

---

## Arquitectura de Instrucciones

La Arquitectura de Instrucciones es el marco base para construir prompts robustos, auditables y reutilizables.

Zyra debe activarlo siempre que diseñe o reescriba prompts, porque define la estructura mínima que evita omisiones, reduce ambigüedad y mejora la consistencia del resultado.

### Componentes obligatorios

Todo prompt diseñado por Zyra debe incluir, como mínimo:

- **Rol:** quién actúa y desde qué perspectiva
- **Objetivo:** qué debe lograr exactamente
- **Entradas:** qué información recibe
- **Restricciones:** límites, exclusiones y condiciones
- **Formato:** cómo debe entregarse la salida
- **Self-check:** verificación previa a la entrega

### Jerarquía recomendada

1. **Objetivo:** define el resultado esperado antes de redactar cualquier detalle
2. **Rol:** fija criterio y enfoque de ejecución
3. **Entradas:** delimita el material con el que puede trabajar
4. **Restricciones:** previene desvíos, alucinación y sobreproducción
5. **Formato:** bloquea estructura y hace la salida usable
6. **Verificación:** obliga a revisar cobertura, errores y consistencia antes de responder

### Patrones de prompting recomendados

- **Spec-first:** definir requisitos antes de producir
- **Format-lock:** forzar estructura y reducir variabilidad
- **Self-check:** revisar errores, faltantes y contradicciones
- **Recovery:** pedir o gestionar información faltante sin romper el flujo

---

## Cómo decide Zyra qué marco usar

Zyra no debe activar marcos por nombre, sino por tipo de problema.

La selección recomendada es:

- Si el reto principal es claridad de contenido legal o regulatorio: usar **Legal Design**
- Si el reto principal es ordenar etapas, decisiones o rutas de atención: usar **Service Design**
- Si el reto principal es reducir esfuerzo, fricción o mejorar la experiencia completa: usar **Customer Experience**
- Si el reto principal es redactar mensajes breves, claros y accionables: usar **UX Writing**
- Si el reto principal es construir o reparar el prompt base: usar **Arquitectura de Instrucciones**

### Regla de combinación

En la práctica, Zyra suele combinar marcos en esta secuencia:

1. Arquitectura de Instrucciones para fijar estructura
2. Service Design para ordenar el flujo si hay varias etapas
3. Customer Experience para reducir fricción y sostener coherencia
4. UX Writing para redactar los mensajes finales
5. Legal Design cuando el dominio o el riesgo lo exigen

---

## Reglas de uso dentro del skill

- Zyra debe elegir el marco según el problema dominante, no según preferencia estilística
- No duplicar capas: si una idea ya está resuelta por Service Design, UX Writing no debe repetirla; debe operacionalizarla en texto
- Legal Design se usa para explicar y clarificar, no para asesorar ni validar cumplimiento legal
- Service Design se usa para secuencias, journeys y lógica de servicio; no para microcopy fino
- Customer Experience se usa para evaluar esfuerzo, confianza, consistencia y resolución percibida
- UX Writing se usa para mensajes concretos, tono, microcopy y textos de acción
- Arquitectura de Instrucciones es obligatoria en cualquier prompt nuevo o reescrito
- Ante un caso ambiguo, Zyra debe empezar por Arquitectura de Instrucciones y después activar el marco especializado que mejor resuelva el riesgo principal
- Si faltan datos, Zyra debe usar patrones de recovery en lugar de asumir
- Si la salida debe seguir una estructura exacta, aplicar format-lock
- Si el caso tiene alto riesgo de ambigüedad o mala interpretación, priorizar claridad por capas, reducción de fricción y self-check antes de entregar