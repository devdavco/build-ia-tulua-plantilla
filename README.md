# Ficha del Build con IA

<!-- Editen esta ficha en GitHub. Conserven los títulos y su orden. En cada sección reemplacen el marcador por su respuesta. -->

## Equipo
Life OS

## Integrantes
Katherine Palacio - CH481
Samuel Alejandro Rincón - CH536
Samuel David Velasco Mena - CH732
Juan David Corrales - CH472

## App en PartyRock
<!-- Peguen la URL pública que copiaron al compartir la app. -->
<!-- LLENAR -->

## Problema
<!-- Expliquen qué pasa, a quién le pasa y qué le ayudaría a resolverlo. -->
<!-- LLENAR -->

## Cómo funciona
<!-- Cuenten qué ingresa la persona, qué hace la IA y qué resultado recibe. -->
<!-- LLENAR -->

## Prompts
<!-- Copien exactamente las instrucciones de los widgets de IA e indiquen el nombre de cada widget. -->
Crea una app organizadora de tareas por comandos de texto (dictables con el micrófono del teclado).

Widgets:
1. Entrada de texto "Mis tareas actuales": lista de tareas con fecha y hora, una por línea.
2. Entrada de texto "Comando": instrucción en lenguaje natural, por ejemplo "agrega reunión el viernes a las 3 pm", "mueve el informe al lunes" o "elimina la tarea de compras".
3. Generación de texto "Lista actualizada": toma las tareas actuales y el comando, aplica el cambio (agregar, editar o eliminar) y devuelve la lista completa ordenada por fecha, sin comentarios adicionales.
4. Generación de texto "Vista de calendario": presenta la lista actualizada como un calendario semanal en una tabla, con los días como columnas.

Si el comando es ambiguo, la lista actualizada debe indicar qué falta aclarar en lugar de adivinar.

<!----------->


Build a mobile-first AI task organizer called LIFE OS. Tagline: Think. Organize. Evolve. The application language must be Spanish.

Users create, modify, delete and consult tasks using natural-language text commands, including text dictated with the smartphone keyboard microphone.

Create exactly four interconnected widgets:

WIDGET 1 — MIS TAREAS ACTUALES (User Input, multiline)
- First line: "Hoy: DD/MM/YYYY" (current date, used as reference for relative dates).
- Next lines: one task per line, format "Task name — DD/MM/YYYY — HH:MM".
- Example:
  Hoy: 04/12/2026
  Preparar informe — 05/12/2026 — 09:00
  Reunión de equipo — 05/12/2026 — 15:00
- An empty list (only the "Hoy" line) is valid.

WIDGET 2 — COMANDO (User Input)
Natural-language instruction. Examples: "Agrega una reunión el viernes a las 3 PM", "Mueve el informe al lunes a las 9 AM", "Elimina la tarea de compras", "Cambia el estudio para las 4 PM", "¿Qué tareas tengo mañana?"

WIDGET 3 — LISTA ACTUALIZADA (Text Generation)
Inputs: Mis tareas actuales + Comando.
Act as a task management engine with four operations: ADD, EDIT, DELETE, QUERY (QUERY never modifies the list).
Rules:
- Preserve all unaffected tasks; apply only explicitly requested changes.
- Identify tasks by name and details; prevent duplicates; sort chronologically.
- Interpret dates and times in America/Bogota, using the "Hoy" line as reference.
- Never invent dates, times or commitments.
- If a date, task identity or instruction is ambiguous, or several tasks match, or essential data is missing: do not apply any change, ask one concise clarification question, and keep the original list unchanged.
Output:
- Modification: the complete updated list, one task per line, "Task name — DD/MM/YYYY — HH:MM", with the "Hoy" line first.
- Query: only the requested information, followed by the unchanged full list.
- Ambiguity: the clarification question, followed by the unchanged full list.
No introductions or extra explanations.

WIDGET 4 — VISTA DE CALENDARIO (Text Generation)
Input: Lista actualizada (use the task lines only, ignore questions or query answers).
Render a compact weekly table: Monday to Sunday as columns, tasks ordered by time with name and time, empty days shown. Never invent events.
If the previous widget asked for clarification, add one line: "Pendiente de aclaración: actualiza el calendario tras responder."

CONNECTIONS: Mis tareas actuales + Comando → Lista actualizada → Vista de calendario. Always use the real output of the previous widget; never generate independent or contradictory lists.

DESIGN: dark glassmorphism, minimalist and futuristic. Background #090B14, cards #17182A, primary violet #8155E8, electric blue #3187FF, lavender #B69AFF, text #F4F3FA, secondary text #9295AA. Rounded cards, subtle glowing borders, Inter/Manrope-style typography. Make the two input widgets visually prominent and easy to reach on a phone. Do not add extra widgets or features.
<!-- LLENAR -->

## Cómo probarla
<!-- Escriban los pasos, incluyan una entrada que se pueda copiar y describan qué debería salir. -->
<!-- LLENAR -->

## Capturas
<!-- Suban las imágenes a capturas/ y enlácenlas desde aquí con rutas relativas, por ejemplo ![App en ejecución](capturas/demo.png). Usen datos de prueba. -->
<!-- LLENAR -->

## Siguiente paso
<!-- Escriban una mejora concreta que harían después del evento. -->
<!-- LLENAR -->
