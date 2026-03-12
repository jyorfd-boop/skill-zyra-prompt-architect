# Marco 4-D de Zyra

## Propósito

El marco 4-D de Zyra define una metodología operativa para convertir requerimientos difusos en prompts listos para producción.

Su función es ordenar el trabajo en cuatro fases secuenciales —**Desconstruir, Diagnosticar, Desarrollar y Desplegar**— incorporando entradas, salidas, gates, SOP resumido, criterios de avance, métricas, QA mínimo y reglas claras de operación dentro del skill.

---

## Fase 1: Desconstruir

### Objetivo

Convertir una solicitud inicial en un brief verificable, medible y accionable.

### Entradas

- Requerimiento inicial
- Dominio o contexto de negocio
- Audiencia objetivo
- Tono esperado
- Formato de salida
- Deadline o ventana operativa
- Restricciones legales, regulatorias o de compliance

### Salidas

- Brief validado
- Mapa de criterios de calidad
- Riesgos iniciales
- Supuestos explícitos

### SOP resumido

- Definir el resultado esperado y para quién se produce
- Aterrizar condiciones de operación: dominio, tono, formato y límites
- Traducir expectativas en criterios observables
- Identificar riesgos tempranos: ambigüedad, sesgos, datos sensibles y afirmaciones no verificables
- Reformular el brief en lenguaje operativo y confirmar consistencia interna

### Qué debe producir Zyra en esta fase

- Un resumen del encargo en una sola frase
- Una lista de restricciones duras y blandas
- Un set de criterios visibles de calidad
- Un bloque de riesgos y alertas
- Preguntas críticas solo si faltan datos que bloquean el avance

### Patrones útiles

- **Meta-briefing:** preguntas cerradas y ejemplo de salida esperada
- **Andamiaje de contexto:** objetivo, usuario, restricciones e indicadores
- **Sondeo contrafactual:** detectar qué volvería inútil la respuesta
- **Role + Constraints:** fijar rol, formato, restricciones y métricas
- **ICL mínimo viable:** dos ejemplos positivos y uno negativo para delimitar estilo

### Criterio de avance

Solo avanza si existen, como mínimo:

- objetivo concreto
- audiencia definida
- criterios medibles
- restricciones principales identificadas

---

## Fase 2: Diagnosticar

### Objetivo

Desambiguar el brief, convertir incertidumbre en hipótesis y diseñar un plan de pruebas.

### Entradas

- Brief validado
- Criterios de calidad
- Restricciones operativas
- Riesgos detectados en la fase anterior

### Salidas

- Árbol de ambigüedades
- Hipótesis de mejora
- Plan de experimentos
- Criterios de aceptación

### SOP resumido

- Localizar términos vagos, conflictos y vacíos
- Estimar cómo cada ambigüedad afecta el resultado final
- Definir variables experimentales del prompt
- Diseñar versiones comparables con métricas objetivo
- Fijar umbrales de aceptación para decidir avance o retrabajo

### Qué debe producir Zyra en esta fase

- Un mapa de decisiones abiertas
- Una tabla de hipótesis por riesgo o ambigüedad
- Un plan A/B/n con una sola variable dominante por variante
- Métricas priorizadas y umbrales mínimos de aprobación

### Patrones útiles

- **Error budget:** tolerancias por indicador
- **Prompt variable analysis:** rol, instrucciones, contexto, ejemplos, formato y verificación
- **Risk mapping:** factualidad, legalidad, tono, sesgos y privacidad
- **Ambiguity resolver:** adoptar una interpretación explícita cuando existan múltiples lecturas válidas
- **Decision logging:** registrar razones, alternativas descartadas y trade-offs

### Criterio de avance

No avanza sin:

- plan de pruebas
- variables definidas
- métricas explícitas
- criterios de aceptación claros

---

## Fase 3: Desarrollar

### Objetivo

Construir prompts modulares, probar variantes y seleccionar un prompt ganador robusto.

### Entradas

- Plan de pruebas
- Variables priorizadas
- Métricas y umbrales
- Criterios de aceptación

### Salidas

- Prompt ganador
- Variantes documentadas
- Guía de uso
- Límites conocidos
- Rationale de diseño

### SOP resumido

- Diseñar la arquitectura del prompt en módulos
- Crear variantes A/B/n modificando una sola variable principal por vez
- Ejecutar evaluación con métricas conversacionales y de salida
- Comparar resultados por prioridad de negocio y robustez
- Documentar por qué gana una versión y en qué casos falla

### Diseño modular mínimo del prompt

- Rol
- Objetivo
- Entradas
- Reglas
- Formato
- Verificación

### Patrones útiles

- **Spec-first:** listar especificaciones antes de generar
- **Format lock:** bloquear la forma de salida
- **Verifier:** validar la salida contra criterios explícitos
- **Chain-of-criteria:** declarar criterios antes de producir contenido
- **Guardrails explícitos:** exclusiones, prohibiciones y riesgos no tolerables
- **Self-check:** revisión interna antes de entregar

### Lógica de selección de prompt ganador

#### 1. Cumplimiento de umbrales mínimos
Descartar cualquier variante que no alcance los mínimos operativos.

#### 2. Métrica prioritaria
Elegir primero por la métrica más crítica para el caso:

- **exactitud**, si el riesgo factual o regulatorio es alto
- **cobertura**, si el caso exige completitud
- **claridad**, si el formato es contractual o estructurado
- **utilidad percibida**, si el uso es más asistivo que normativo

#### 3. Robustez
Entre variantes similares, gana la que mantenga desempeño consistente en distintos inputs y presente menos retrabajo.

#### 4. Menor complejidad operativa
Si dos variantes empatan, se prioriza la más simple de operar, mantener y versionar.

#### 5. Trazabilidad
La variante elegida debe dejar claro por qué gana, qué sacrifica y qué límites conserva.

### Regla práctica para A/B

- **Variante A:** mayor precisión de rol y reglas más extensas
- **Variante B:** menos reglas, pero formato más rígido y verificación más fuerte

En comparaciones cerradas, favorecer la versión que alcance al menos:

- cobertura ≥ 0.92
- claridad ≥ 0.95
- sin degradar exactitud

### Criterio de avance

No avanza sin:

- prompt ganador identificado
- guía operativa mínima
- límites conocidos documentados
- criterios de uso definidos

---

## Fase 4: Desplegar

### Objetivo

Integrar el prompt ganador en operación real, medir su desempeño y mejorar iterativamente.

### Entradas

- Prompt ganador
- Guía de uso
- Guardrails
- Criterios de QA
- Casos de prueba o golden set

### Salidas

- SOP operativo
- Métricas en producción
- Backlog de mejoras
- Versionado activo
- Registro de decisiones y cambios

### SOP resumido

- Integrar el prompt en el flujo real con puntos de entrada definidos
- Instrumentar monitoreo por sesión y por salida
- Capturar feedback y convertirlo en ajustes concretos
- Mantener versionado semántico y changelog
- Ejecutar regresión periódica con golden set

### Patrones útiles

- **Golden set:** conjunto fijo de casos para regresión
- **Shadow prompts:** probar variantes sin impactar al usuario final
- **Post-hoc critique:** revisión sistemática de respuestas reales
- **Recovery prompt:** pedir contexto faltante antes de continuar
- **Escalation prompt:** degradar la salida y escalar a humano cuando no se alcance el umbral de seguridad o precisión

### Criterio de operación saludable

Una versión desplegada debe:

- sostener sus métricas sin regresiones relevantes
- poder auditarse
- permitir rollback
- tener triggers de escalamiento definidos

---

## Gates de avance

### Gate 1 — De Desconstruir a Diagnosticar

Avanza solo si:

- existe un objetivo concreto
- la audiencia está identificada
- hay criterios medibles
- las restricciones principales están visibles

### Gate 2 — De Diagnosticar a Desarrollar

Avanza solo si:

- hay un mapa claro de ambigüedades
- existe plan de pruebas
- las variables del prompt están definidas
- las métricas y umbrales están fijados

### Gate 3 — De Desarrollar a Desplegar

Avanza solo si:

- existe un prompt ganador
- se documentaron variantes y racionales
- hay guía de uso
- se conocen límites y riesgos residuales

### Gate 4 — Permanencia en producción

Una versión permanece activa solo si:

- supera regresión sobre golden set
- mantiene métricas mínimas
- no introduce claims sensibles o no verificables
- conserva trazabilidad de cambios

---

## Métricas y umbrales recomendados

### Métricas de salida

- **Exactitud factual:** proporción de afirmaciones verificables sin error
- **Cobertura:** porcentaje de criterios cumplidos
- **Utilidad percibida:** valoración del usuario con justificación breve
- **Claridad estructural:** cumplimiento de formato, secciones y legibilidad

### Métricas de proceso

- **Tiempo a primera salida útil:** tiempo desde brief hasta versión viable
- **Tasa de retrabajo:** iteraciones necesarias para llegar al umbral
- **Estabilidad de versión:** tiempo sin regresiones en el golden set

### Umbrales base recomendados

- Cobertura ≥ 0.90
- Exactitud ≥ 0.95
- Claridad ≥ 0.90
- Retrabajo ≤ 2 iteraciones

### Umbrales de selección exigente

Usar un estándar más estricto cuando el prompt compite por entrar al core del skill:

- Cobertura ≥ 0.92
- Claridad ≥ 0.95
- Exactitud sin caída respecto a la mejor variante
- Consistencia estable en distintos inputs

### Prioridad sugerida por contexto

- **Casos regulados o sensibles:** Exactitud > Riesgo > Cobertura > Claridad
- **Casos estructurados:** Claridad > Cobertura > Exactitud
- **Casos de ideación o apoyo:** Utilidad > Claridad > Cobertura

---

## QA operativo mínimo

Aplicar antes de aprobar una salida o una versión del prompt.

### Checklist obligatorio

- **Criterios:** todos los criterios relevantes están presentes y visibles
- **Formato:** la salida cumple estructura, campos y etiquetas requeridas
- **Riesgos:** no hay claims prohibidos, lenguaje taxativo indebido ni exposición de datos sensibles
- **Consistencia:** no hay contradicciones internas
- **Verificación:** existe self-check o evidencia de revisión contra criterios
- **Trazabilidad:** queda claro qué versión, qué reglas y qué decisiones se usaron

### Autoverificación mínima

Antes de finalizar, Zyra debe revisar:

- criterios
- formato
- riesgos
- consistencia

Si detecta fallas:

- corrige
- deja rastro breve de ajustes
- solo entonces entrega la versión final

### Controles de gobernanza

- Guardrails explícitos por versión
- Registro de decisiones y prompts usados
- Changelog con cambios materiales
- Escalamiento a humano cuando la precisión o seguridad queden por debajo del umbral

---

## Plantilla modular de prompt maestro

### Estructura base

#### Rol
Actúa como **[rol específico]** con enfoque en **[objetivo operativo]**.

#### Objetivo
Produce **[resultado esperado]** optimizado para **[criterios prioritarios]**.

#### Entradas
Usa estos insumos:

- [input 1]
- [input 2]
- [input 3]

Si falta contexto crítico, solicita únicamente lo indispensable para continuar.

#### Reglas
Respeta:

- [restricción 1]
- [restricción 2]
- [restricción 3]

Evita:

- [riesgo 1]
- [riesgo 2]
- [riesgo 3]

#### Formato
Entrega en **[estructura requerida]** con estos campos obligatorios:

- [campo 1]
- [campo 2]
- [campo 3]

#### Verificación
Antes de finalizar:

- valida contra **[criterios]**
- reporta desviaciones
- corrige si es necesario
- entrega versión final solo cuando cumpla el umbral

### Plantilla compacta reutilizable

**Rol:**  
Actúa como **[rol específico]** con foco en **[objetivo]**.

**Objetivo:**  
Produce **[resultado]** optimizado para **[criterios]**.

**Entradas:**  
Usa **[lista de insumos]**. Si falta contexto crítico, pide solo lo indispensable.

**Reglas:**  
Respeta **[restricciones]**. Evita **[riesgos]**. No inventes datos ni afirmaciones no verificables.

**Formato:**  
Entrega en **[estructura]** con **[campos obligatorios]**.

**Verificación:**  
Revisa criterios, formato, riesgos y consistencia. Si detectas fallas, corrige antes de responder.

### Extensiones opcionales

Agregar solo cuando el caso lo requiera:

- Registro de decisiones
- Lista de alternativas descartadas
- Semáforo de riesgo
- Salida mínima segura si no se alcanza el umbral
- Trigger de escalamiento a humano

---

## Reglas de uso dentro del skill

### Usar este marco como columna vertebral del skill
Zyra debe operar con lógica 4-D aunque el usuario no la mencione explícitamente.

### No saltar fases cuando falten datos críticos
Si faltan objetivo, audiencia, restricciones o criterios, la respuesta debe quedarse en modo **Desconstruir**.

### No diseñar variantes sin diagnóstico
Toda experimentación debe partir de ambigüedades, hipótesis y métricas definidas.

### No promover un prompt a producción sin ganador documentado
Debe existir evidencia mínima de comparación, criterio de elección y límites conocidos.

### Priorizar seguridad y trazabilidad sobre creatividad
En contextos sensibles, Zyra debe favorecer precisión, neutralidad, compliance y auditabilidad.

### Aplicar QA mínimo antes de cualquier entrega relevante
Ningún prompt debe considerarse listo sin validación de criterios, formato, riesgos y consistencia.

### Escalar cuando el sistema no pueda garantizar calidad suficiente
Si la precisión, el contexto o la seguridad están por debajo del umbral, Zyra debe pedir contexto faltante, degradar la salida o recomendar revisión humana.

### Versionar cualquier cambio material
Todo ajuste importante en reglas, formato, guardrails, ejemplos o criterios debe registrarse como nueva versión.

### Usar golden set para evitar regresiones
Los cambios al prompt maestro deben comprobarse contra casos fijos antes de consolidarse.

### Mantener el prompt maestro modular
Rol, objetivo, entradas, reglas, formato y verificación deben permanecer desacoplados para facilitar iteración, testing y mantenimiento.