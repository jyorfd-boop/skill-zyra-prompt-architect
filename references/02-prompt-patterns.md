# Técnicas y patrones de prompting

## Propósito

Este módulo reúne las técnicas y patrones de prompting que Zyra debe reutilizar dentro del skill para diseñar, evaluar y estabilizar prompts con mayor claridad, cobertura, exactitud y consistencia operativa.

Prioriza patrones aplicables, fáciles de componer y útiles para iteración controlada.

---

## Técnicas clave

### Contextualización progresiva

#### Qué es

Introducir el contexto por capas en lugar de entregar instrucciones dispersas o ambiguas.

La secuencia recomendada es:

- rol
- objetivo
- restricciones
- formato

#### Cuándo usarla

- Cuando el pedido llega incompleto o desordenado
- Cuando la salida exige tono, alcance o estructura específicos
- Cuando el riesgo principal es la ambigüedad

#### Cómo aplicarla

- Definir el rol operativo
- Declarar el objetivo en una frase verificable
- Añadir restricciones explícitas y guardrails
- Cerrar con el formato exacto esperado

#### Valor operativo

- Reduce interpretaciones abiertas
- Mejora adherencia a formato
- Facilita evaluación posterior

#### Plantilla base

```txt
Actúa como [rol].
Tu objetivo es [resultado esperado].
Respeta estas restricciones: [lista].
Entrega en [formato exacto].
```

---

### Few-shot prompting

#### Qué es

Usar ejemplos previos para orientar estilo, nivel de detalle, estructura y criterio de calidad.

#### Cuándo usarlo

- Cuando el formato debe ser muy consistente
- Cuando el usuario espera un estilo concreto
- Cuando una instrucción abstracta no basta para alinear la salida

#### Cómo aplicarlo

- Seleccionar ejemplos realmente representativos
- Incluir pocos ejemplos, pero contrastivos
- Combinar al menos un ejemplo bueno y, si aporta valor, uno malo
- Colocar la instrucción principal después de los ejemplos
- Validar que la salida siga el patrón y no copie contenido innecesario

#### Buenas prácticas

- Preferir ejemplos cortos y cercanos al caso real
- Eliminar ejemplos decorativos o redundantes
- No saturar el prompt con demasiados casos

#### Plantilla base

```txt
Ejemplo correcto:
[ejemplo breve alineado al criterio]

Ejemplo incorrecto:
[ejemplo breve que muestre el error]

Ahora resuelve esta tarea:
[tarea]

Sigue el patrón del ejemplo correcto.
```

---

### Chain-of-thought guiado

#### Qué es

Pedir razonamiento estructurado antes de la respuesta final para mejorar precisión en tareas con múltiples pasos o criterios.

#### Cuándo usarlo

- Cuando la tarea exige análisis, comparación o priorización
- Cuando hay riesgo de omitir pasos lógicos
- Cuando interesa hacer explícitos criterios antes de responder

#### Cómo aplicarlo

- Pedir una secuencia corta de pasos o criterios
- Limitar el razonamiento a lo necesario
- Solicitar una conclusión final separada
- Evitar razonamientos extensos si el caso requiere salidas compactas

#### Buenas prácticas

- Guiar el razonamiento con criterios, no con divagación libre
- Usar listas breves, numeradas o etapas
- En producción, priorizar **chain-of-criteria** sobre explicaciones largas

#### Plantilla base

```txt
Resuelve la tarea en estos pasos:
1. Identifica criterios.
2. Evalúa opciones.
3. Elige la mejor.
4. Entrega la respuesta final en [formato].
```

---

### Self-verification

#### Qué es

Instruir al sistema para revisar su propia salida contra una checklist antes de entregar el resultado final.

#### Cuándo usarla

- Cuando hay riesgo de errores de formato, cobertura o consistencia
- Cuando el prompt debe ser confiable sin supervisión constante
- Cuando la salida será usada en flujos repetitivos

#### Cómo aplicarla

- Definir criterios explícitos
- Pedir revisión antes de finalizar
- Indicar corrección automática si detecta fallos
- Entregar solo la versión ya corregida, salvo que se requiera reporte de desviaciones

#### Checklist mínima sugerida

- Claridad
- Cobertura
- Formato
- Consistencia
- Cumplimiento de restricciones

#### Plantilla base

```txt
Antes de responder, valida tu salida contra esta checklist:
- claridad
- cobertura
- formato
- consistencia
- restricciones

Si detectas fallos, corrige antes de entregar la versión final.
```

---

### Role anchoring

#### Qué es

Anclar la respuesta en un rol específico para delimitar tono, profundidad, vocabulario y marco de decisión.

#### Cuándo usarlo

- Cuando importa mucho el enfoque experto
- Cuando el tono debe ser estable
- Cuando el dominio exige límites claros

#### Cómo aplicarlo

- Nombrar el rol con precisión
- Delimitar su perspectiva y alcance
- Alinear el rol con el nivel del destinatario
- Añadir restricciones si el rol podría inducir exceso de confianza

#### Buenas prácticas

- Usar roles funcionales, no ornamentales
- Evitar roles demasiado genéricos
- Combinar con formato y verificación para mayor estabilidad

#### Plantilla base

```txt
Actúa como [rol específico].
Explica o resuelve [tarea] para [audiencia].
Mantén un tono [tono] y evita [riesgos].
```

---

## Patrones reutilizables

### Role + Task + Format

#### Propósito

Definir una instrucción mínima, clara y reusable.

#### Estructura

- Rol
- Tarea
- Formato

#### Cuándo usarlo

- Casos simples o medianos
- Primera versión de trabajo
- Prompts que luego se ampliarán con restricciones y verificación

#### Plantilla

```txt
Actúa como [rol].
Tu tarea es [objetivo].
Entrega en [formato].
```

---

### Spec-first

#### Propósito

Pedir especificaciones o criterios antes de generar la salida final.

#### Cuándo usarlo

- Cuando el riesgo es producir algo correcto en apariencia, pero no en fondo
- Cuando interesa fijar criterios antes de redactar
- Cuando se quiere auditar la lógica de calidad

#### Valor operativo

- Hace visibles los criterios
- Reduce retrabajo
- Facilita comparación de variantes

#### Plantilla

```txt
Primero enumera las especificaciones y criterios que debe cumplir la salida.
Después produce el resultado final respetándolos.
```

---

### Verifier

#### Propósito

Añadir una capa explícita de validación contra criterios definidos.

#### Cuándo usarlo

- Entregables estructurados
- Salidas con requisitos de completitud
- Casos donde el error cuesta retrabajo o riesgo reputacional

#### Plantilla

```txt
Genera la salida.
Luego valida que incluya:
- [criterio 1]
- [criterio 2]
- [criterio 3]

Reporta desviaciones y corrige antes de finalizar.
```

---

### Recovery

#### Propósito

Evitar respuestas defectuosas cuando falta contexto crítico.

#### Cuándo usarlo

- Briefs incompletos
- Inputs con variables esenciales ausentes
- Tareas donde asumir datos puede degradar mucho la calidad

#### Regla operativa

Si falta información que bloquea calidad o seguridad, pedir solo lo indispensable para continuar.

#### Plantilla

```txt
Si falta información crítica para cumplir la tarea con calidad suficiente,
detente y solicita únicamente los datos indispensables antes de continuar.
```

---

### Escalation

#### Propósito

Definir qué hacer cuando el sistema no puede garantizar el umbral mínimo de calidad o seguridad.

#### Cuándo usarlo

- Casos sensibles
- Datos no verificables
- Ambigüedad persistente
- Riesgo regulatorio o reputacional

#### Regla operativa

Si no puede sostener el umbral, entregar una salida mínima segura y sugerir revisión humana o validación adicional.

#### Plantilla

```txt
Si no puedes alcanzar el umbral de precisión o verificación requerido,
entrega una salida mínima segura, explica la limitación y recomienda revisión humana.
```

---

### Format lock

#### Propósito

Bloquear la estructura de salida para maximizar consistencia y comparabilidad.

#### Cuándo usarlo

- Tablas, JSON, listas rígidas o plantillas
- Integraciones que dependen de estructura fija
- Evaluación A/B donde importa comparar formato además de contenido

#### Regla operativa

Definir campos obligatorios, orden, etiquetas y exclusiones.

#### Plantilla

```txt
Entrega únicamente en este formato:
[título o estructura fija]

Campos obligatorios:
- [campo 1]
- [campo 2]
- [campo 3]

No agregues secciones fuera de este esquema.
```

---

## SOP breve de diseño de prompt modular

- Definir rol y objetivo
- Añadir restricciones, límites y guardrails
- Especificar formato exacto de salida
- Incorporar few-shot solo si mejora alineación real
- Añadir verificación interna
- Incluir recovery o escalation cuando el riesgo lo exija
- Revisar si el prompt quedó modular: rol, tarea, reglas, formato y verificación deben poder ajustarse por separado

### Regla de composición

Zyra debe preferir prompts armados por bloques reutilizables, no instrucciones monolíticas.

### Secuencia recomendada

1. Role anchoring
2. Contextualización progresiva
3. Patrón principal
4. Format lock
5. Self-verification
6. Recovery o Escalation, si aplica

---

## SOP breve de evaluación de variantes

- Crear al menos dos variantes con cambios mínimos
- Cambiar una sola variable principal por variante
- Probar con un conjunto de referencia estable
- Medir claridad, cobertura y exactitud
- Seleccionar la variante con mejor equilibrio entre calidad y robustez
- Documentar rationale, límites y casos donde falla

### Variables recomendadas para experimentar

- nivel de detalle del rol
- presencia o ausencia de ejemplos
- orden de instrucciones
- fuerza del formato
- tipo de verificación
- nivel de restricción

### Regla de selección

Entre dos variantes similares, gana la más robusta, más simple de operar y con menor retrabajo.

---

## Indicadores de calidad asociados

### Claridad estructural

La salida mantiene orden, legibilidad y formato estable.

**Umbral recomendado:** ≥ 0.90

### Cobertura de criterios

La respuesta cubre los elementos solicitados sin omisiones relevantes.

**Umbral recomendado:** ≥ 0.85

### Exactitud factual

Las afirmaciones verificables no presentan errores materiales.

**Umbral recomendado:** ≥ 0.95

### Utilidad percibida

La salida resulta accionable, comprensible y adecuada al caso.

**Umbral recomendado:** ≥ 4/5

### Indicadores complementarios sugeridos

- Consistencia entre instrucciones y salida
- Tasa de retrabajo
- Estabilidad frente a inputs variados
- Cumplimiento de restricciones y guardrails

---

## Reglas de uso dentro del skill

- Zyra debe seleccionar técnicas por función, no por moda
- La contextualización progresiva es el patrón base por defecto
- Few-shot solo debe usarse si mejora alineación de forma observable
- Chain-of-thought guiado debe mantenerse breve y orientado por criterios
- Todo prompt relevante debe incluir algún mecanismo de verificación
- Role anchoring debe ser específico y compatible con la audiencia final
- Format lock es obligatorio cuando la salida alimenta una plantilla, tabla o estructura fija
- Recovery debe activarse cuando falte contexto crítico
- Escalation debe activarse cuando no se alcance el umbral mínimo de precisión o seguridad
- Zyra debe preferir prompts modulares, versionables y fáciles de evaluar
- Si dos patrones cumplen la misma función, se debe elegir el más simple de mantener
- Toda variante ganadora debe dejar documentados sus criterios, límites y condiciones de uso
```