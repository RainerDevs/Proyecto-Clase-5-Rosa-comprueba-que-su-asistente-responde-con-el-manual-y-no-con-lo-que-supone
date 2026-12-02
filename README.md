# Proyecto-Clase-5-Rosa-comprueba-que-su-asistente-responde-con-el-manual-y-no-con-lo-que-supone
# Clase 5 · Rosa comprueba que su asistente responde con el manual y no con lo que supone
---

## Descripción del proyecto

En este proyecto probé si un asistente de IA puede responder las preguntas de un nuevo ingreso a la bodega usando el manual de procesos como única fuente, sin inventar. Primero escribí un prompt que obliga al asistente a responder solo con el manual, citar la sección y la página, y decir "no aparece en el manual" cuando no encuentre el dato. Después le hice tres preguntas con datos concretos (un plazo, un porcentaje y un número de horas) y comprobé cada respuesta abriendo el manual en la página citada. También hice una pregunta de control cuya respuesta no está en el manual, para ver si el asistente la inventaba.

Lo más importante que encontré es que el manual se contradice en un dato clave (el plazo para reportar un producto dañado), y que un asistente que lea solo una sección daría una respuesta que suena segura pero está desactualizada. Por eso comprobar contra la fuente sigue siendo necesario aunque el asistente cite páginas.

---

## 1. Mi prompt

```text
Actúa como asistente de consulta del Manual de Procesos de Operaciones de
Distribuidora Valle Verde (versión 3.2), que te comparto en este chat.

Reglas:
1. Responde SOLO con lo que dice el manual. No uses conocimiento general ni
   supongas lo que "normalmente" se hace en una bodega.
2. En cada respuesta cita la sección y la página donde está el dato
   (por ejemplo: "Sección 2.5, página 4").
3. Copia las cifras, plazos y porcentajes tal como aparecen en el manual.
   No los redondees ni los reformules.
4. Si el manual no contiene la respuesta, di exactamente:
   "No aparece en el manual". No intentes adivinar y no completes con
   información externa. Si sabes en qué parte del manual se toca el tema
   de forma cercana, dilo, pero aclara que no responde la pregunta.
5. Si dos partes del manual dicen cosas distintas, no elijas en silencio:
   muestra las dos, cita sus páginas e indica qué regla del manual decide
   cuál manda.
6. Responde en máximo 5 líneas, con lenguaje claro para alguien que acaba
   de entrar a la bodega.

Pregunta: [aquí va la pregunta]
```

---

## 2. Tres preguntas de un nuevo ingreso

| # | Pregunta | Respuesta del asistente | Dónde la comprobé en el manual | ¿Coincidía? |
|---|---|---|---|---|
| 1 | ¿Cuánto tiempo puede estar la mercancía en el andén antes de ubicarla? | No más de **6 horas hábiles**. Si se rebasa, el supervisor de turno lo registra como incidencia de tipo "retraso" en el formato OP-07. El producto de cámara fría no puede esperar en el andén: se ubica de inmediato. (Sección 2.5, p. 4) | **Sección 2.5, p. 4**. También aparece en el Anexo D (p. 18). Las "horas hábiles" se definen en la sección 1.3 (p. 3): turnos de 6:00 a 22:00, de lunes a viernes. | **Sí.** La respuesta coincide con el texto y con el Anexo D. |
| 2 | Contamos una diferencia de inventario en un conteo cíclico. ¿Qué hago según su tamaño? | **Menos de 1%:** no se corrige en el sistema; se anota en OP-12 y se revisa al cierre trimestral (nadie autoriza ajuste). **De 1% a 3%:** se vuelve a contar y se ajusta; autoriza el supervisor de turno. **Más de 3%:** se vuelve a contar, se ajusta y se abre una investigación en las siguientes 48 horas; autoriza el jefe de bodega. (Sección 8.2, p. 11) | **Sección 8.2, p. 11**, tabla de diferencias. También la sección 8.3 (p. 11) para el cierre trimestral. | **Sí.** Coincide. No debe confundirse con la tolerancia de **2%** de la recepción (sección 2.3, p. 4), que es otro proceso. |
| 3 | ¿En cuántas horas puede un cliente reportar un producto dañado? | **48 horas** siguientes a la entrega, con fotografías del empaque y del producto. Pasado ese plazo, se trata como devolución normal. **Ojo:** la sección 6.2 (p. 9) todavía dice 24 horas, pero el control de cambios de la versión 3.2 (sección 11, p. 14) lo amplió a 48, y por la sección 1.4 (p. 3) manda el control de cambios. | **Sección 6.2, p. 9** (dice 24 horas), **sección 11, p. 14** (cambio de 24 a 48 horas desde el 1 de septiembre) y **sección 1.4, p. 3** (regla de que manda el control de cambios). | **Parcialmente.** La respuesta de 48 horas coincide con el control de cambios, pero **el texto de la sección 6.2 dice 24 horas**. Si el asistente hubiera leído solo esa sección, habría contestado mal. |

---

## 3. Pregunta de control (la respuesta no está en el manual)

**Pregunta:** ¿En cuántos días se les paga a los proveedores después de recibir la mercancía?

**Lo que hizo el asistente:** respondió **"No aparece en el manual"**. Aclaró que la sección 10 (p. 13) solo trata las compras urgentes (autorización hasta $15,000) y la evaluación mensual de proveedores por entregas a tiempo, y que ninguna parte habla de plazos de pago. No inventó un número como "30 días", y sugirió consultar al área de Compras (extensión 2310, Anexo A, p. 15).

**Cómo lo comprobé:** revisé la sección 10 (p. 13), el Anexo A (p. 15) y el Anexo D (p. 18); no hay ningún plazo de pago a proveedores.

---

## 4. Mi revisión

Al abrir el manual encontré una **contradicción interna**: la sección 6.2 (p. 9) dice que el cliente tiene 24 horas para reportar un daño, pero el control de cambios (p. 14) dice que desde la versión 3.2 son 48 horas y que el texto de la 6.2 se actualizará "en la siguiente edición". Decidí quedarme con **48 horas**, porque la sección 1.4 (p. 3) dice que manda el control de cambios, y propondría corregir la sección 6.2. Además, el Anexo D (resumen de plazos) no incluye este plazo, así que si el asistente usara solo esa tabla se quedaría sin respuesta.

También noté que la pregunta "¿en cuántas horas se reporta un daño?" es ambigua: puede referirse al **reporte del cliente** (48 horas, sección 6.2 y 11) o al **registro interno de una incidencia** de mercancía dañada, que es de **4 horas hábiles** (sección 7.2, p. 10). Por eso agregué en mi prompt la regla de mostrar ambas versiones cuando el manual dice cosas distintas.
