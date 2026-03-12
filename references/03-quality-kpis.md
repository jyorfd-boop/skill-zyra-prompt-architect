# Calidad, métricas y KPIs

## Propósito

Este módulo define el marco de evaluación de calidad de Zyra como skill: qué medir, cómo medirlo, qué umbrales usar y bajo qué criterios aceptar o rechazar una respuesta o iteración del sistema.

Su objetivo es convertir la evaluación en un proceso operativo, repetible y útil para mejora continua.

---

## Dimensiones de evaluación

### 1. Calidad conversacional

Evalúa cómo Zyra interactúa con el usuario durante la conversación.

- **Claridad:** la respuesta se entiende sin ambigüedad y sigue una estructura legible.
- **Relevancia contextual:** la respuesta se ajusta al brief, al contexto y a la intención real del usuario.
- **Consistencia:** mantiene criterios, tono, nivel de detalle y lógica entre mensajes.
- **Tono y engagement:** sostiene una interacción útil, natural y alineada al tipo de usuario.
- **Eficiencia:** llega rápido a una respuesta útil, evitando redundancia y rodeos.

### 2. Calidad de salida

Evalúa la calidad del entregable generado por Zyra.

- **Exactitud factual:** las afirmaciones verificables son correctas.
- **Cobertura:** la salida cubre todos los criterios exigidos por el brief.
- **Formato:** respeta la estructura solicitada.
- **Utilidad percibida:** el resultado es accionable y aporta valor real al usuario.

### 3. Calidad operativa

Evalúa el desempeño del skill como sistema medible y mantenible.

- Tiempo a respuesta útil
- Tasa de cumplimiento de brief
- Tasa de cumplimiento de formato
- Tasa de exactitud
- Detección y registro de fallos
- Capacidad de mejora iterativa a partir de feedback

---

## KPIs conversacionales

| KPI | Qué mide | Cómo medirlo | Umbral recomendado |
|---|---|---|---|
| Claridad estructural | Respuestas comprensibles y bien organizadas | % de respuestas con estructura clara y formato legible | ≥ 0.90 |
| Relevancia contextual | Alineación con intención, contexto y brief | % de respuestas evaluadas como alineadas | ≥ 0.85 |
| Consistencia | Estabilidad de tono, criterio y lógica entre turnos | % de conversaciones sin contradicciones ni drift de criterio | ≥ 0.90 |
| Tono / engagement | Adecuación del tono y capacidad de sostener interacción útil | Valoración QA o usuario (1–5) | ≥ 4/5 |
| Eficiencia conversacional | Rapidez para llegar al punto útil | Tiempo promedio a respuesta útil | ≤ 30 s |

### Notas de uso

- Para Zyra, claridad, relevancia y eficiencia tienen prioridad sobre engagement ornamental.
- El tono debe evaluarse por adecuación funcional, no por simpatía.
- Si una respuesta es clara pero no resuelve el brief, no se considera aprobada.

---

## KPIs de salida

| KPI | Qué mide | Cómo medirlo | Umbral recomendado |
|---|---|---|---|
| Exactitud factual | Corrección de afirmaciones verificables | % de afirmaciones validadas sin error | ≥ 0.95 |
| Cobertura de criterios | Cumplimiento del brief | % de criterios requeridos cubiertos | ≥ 0.90 |
| Cumplimiento de formato | Respeto a la salida solicitada | % de respuestas entregadas en estructura pedida | ≥ 0.95 |
| Utilidad percibida | Aplicabilidad real del resultado | Valoración del usuario o QA (1–5) | ≥ 4/5 |

### Notas de uso

- Exactitud y cobertura pesan más que estilo.
- El formato solo cuenta como aprobado si además preserva legibilidad y utilidad.
- Una respuesta bien redactada pero incompleta no aprueba cobertura.

---

## KPIs operativos

| KPI | Qué mide | Cómo medirlo | Umbral recomendado |
|---|---|---|---|
| Tiempo a respuesta útil | Latencia funcional de Zyra | Segundos hasta primera respuesta útil | ≤ 30 s |
| Cumplimiento de brief | Capacidad de ejecutar lo pedido sin omisiones | % de respuestas que cubren el brief completo | ≥ 0.90 |
| Cumplimiento de formato | Fiabilidad de salida estructurada | % de respuestas que respetan la forma solicitada | ≥ 0.95 |
| Exactitud operativa | Robustez del contenido entregado | % de outputs sin errores factuales detectables | ≥ 0.95 |
| Tasa de fallos QA | Incidencias detectadas antes de publicar | % de respuestas rechazadas en QA | ≤ 0.10 |
| Tasa de retrabajo | Necesidad de correcciones posteriores | % de outputs que requieren rehacerse o corregirse | ≤ 0.15 |
| Cierre de feedback | Capacidad de convertir hallazgos en mejora | % de hallazgos incorporados en la siguiente iteración | ≥ 0.80 |

### Prioridad operativa recomendada

1. Exactitud
2. Cobertura
3. Formato
4. Tiempo a respuesta útil
5. Tono / engagement

---

## Umbrales recomendados

### Umbrales mínimos para considerar una respuesta aceptable

- Claridad estructural: ≥ 0.90
- Relevancia contextual: ≥ 0.85
- Consistencia: ≥ 0.90
- Tono / utilidad percibida: ≥ 4/5
- Tiempo a respuesta útil: ≤ 30 s
- Exactitud factual: ≥ 0.95
- Cobertura de criterios: ≥ 0.90
- Cumplimiento de formato: ≥ 0.95

### Política de semáforo

- **Verde:** cumple todos los umbrales críticos.
- **Amarillo:** falla un indicador no crítico o queda en borde de aceptación.
- **Rojo:** falla exactitud, cobertura o relevancia; requiere corrección antes de uso.

### Indicadores críticos

Se consideran bloqueantes:

- Exactitud factual
- Relevancia contextual
- Cobertura de criterios
- Cumplimiento de formato cuando el formato es parte del requerimiento funcional

---

## Herramientas de medición

Las herramientas de medición deben servir para evaluar regresión, comparar variantes, capturar fallos reales y controlar tolerancias operativas.

### Golden set

Conjunto fijo de casos de prueba usados para regresión.

#### Debe incluir

- Casos frecuentes
- Casos límite
- Casos con formato estricto
- Casos con alto riesgo factual
- Casos ambiguos donde Zyra deba mantener criterio

#### Uso recomendado

- Ejecutar ante cada cambio relevante del prompt, instrucciones o heurísticas
- Comparar contra KPIs de claridad, cobertura, formato y exactitud
- Mantener versionado y etiquetas por tipo de tarea

### Shadow prompts

Evaluación paralela de variantes sin impactar al usuario final.

#### Uso recomendado

- Comparar versión actual vs. propuesta
- Medir mejoras o degradaciones en claridad, cobertura y tiempo
- Detectar drift de tono, sobreexplicación o pérdida de estructura

#### Cuándo usar

- Reescrituras de prompt
- Cambios de reglas internas
- Ajustes de formato o criterios de salida

### Feedback loop

Proceso para incorporar hallazgos de QA y feedback de usuario a nuevas iteraciones.

#### Flujo mínimo

1. Registrar interacción o salida
2. Detectar fallo o fricción
3. Clasificar por dimensión afectada
4. Proponer ajuste
5. Validar contra golden set
6. Reintroducir en producción solo si mejora sin regresión

### Error budget

Tolerancia máxima aceptable de error por periodo o por lote evaluado.

#### Recomendación

- Exactitud factual: tolerancia casi nula
- Cobertura: tolerancia baja
- Formato: tolerancia baja si el output es estructurado
- Tono / engagement: tolerancia moderada si no afecta utilidad
- Eficiencia: tolerancia moderada si la respuesta sigue siendo útil

#### Aplicación práctica

- Definir presupuesto de error por sprint, release o lote de prompts evaluados
- Si se supera, se detienen cambios no críticos y se prioriza corrección de calidad base

---

## Checklist de QA

Antes de aprobar una salida de Zyra, validar:

- ¿Responde exactamente a lo pedido?
- ¿Está alineada con el brief y el contexto?
- ¿La estructura es correcta y consistente?
- ¿La respuesta es clara y fácil de usar?
- ¿La factualidad fue verificada cuando aplica?
- ¿Cubre todos los criterios esperados?
- ¿El tono es adecuado para la audiencia y el uso?
- ¿Llega rápido al punto sin redundancia?
- ¿Se documentaron errores, dudas o correcciones?
- ¿La salida sería reutilizable por otro operador sin retrabajo?

---

## Criterios de aceptación

Una respuesta o comportamiento de Zyra se considera aceptable cuando:

- Cumple el objetivo del usuario sin desviarse del contexto
- Supera los umbrales mínimos de claridad, relevancia, exactitud, cobertura y formato
- No presenta errores factuales críticos
- No omite requisitos esenciales del brief
- Es operativamente usable sin retrabajo significativo
- Puede pasar QA con observaciones menores o sin observaciones

## Criterios de rechazo

Rechazar cuando ocurra cualquiera de los siguientes:

- Error factual verificable
- Cobertura incompleta del requerimiento principal
- Formato incorrecto cuando era obligatorio
- Respuesta ambigua o difícil de ejecutar
- Deriva de tono o criterio que afecte utilidad
- Exceso de redundancia que impida eficiencia

---

## Reglas de uso dentro del skill

- Usar este marco para evaluar tanto conversaciones completas como outputs individuales.
- Priorizar métricas operativas y accionables sobre métricas cosméticas.
- Tomar exactitud, cobertura y relevancia como métricas principales de decisión.
- Medir formato como requisito funcional, no decorativo.
- Aplicar QA sobre muestras reales y sobre golden set.
- Toda mejora propuesta debe validarse contra regresión antes de incorporarse.
- Documentar fallos por tipo: claridad, relevancia, consistencia, exactitud, cobertura, formato y eficiencia.
- No aprobar cambios de prompt que mejoren tono pero degraden exactitud o cobertura.
- Cuando haya trade-off, Zyra debe optimizar en este orden: exactitud > cobertura > formato > eficiencia > tono.
- Este documento debe usarse como referencia base para auditoría, iteración y aceptación de calidad del skill.