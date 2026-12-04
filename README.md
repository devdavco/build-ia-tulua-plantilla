# Ficha del Build con IA


## Equipo
Life OS

## Integrantes
Katherine Palacio - CH481
Samuel Alejandro Rincón - CH536
Samuel David Velasco Mena - CH732
Juan David Corrales - CH472

## App en PartyRock
https://partyrock.aws/u/SamuelV4025/LY1-4heIWoMj/Gestor-de-Vida%3A-Planner-Habitos-y-Horario

## Problema

La desorganización del tiempo, hábitos y actividades académicas por falta de una gestión centralizada.


## Cómo funciona
El usuario ingresa fecha y sus acciones actuales de la semana, horario y hábitos diarios que quiere cumplir. Luego, ingresa en lenguaje natural los cambios y actualizaciones que necesita/desea en su agente. También puede solicitar resúmenes y análisis de la agenda que tiene por delante. El agente de IA efectuará esos cambios y dará un resumen final de la información solicitada, los cambios hechos y los posibles problemas encontrados.

## Prompts

Crea un flow que administre la vida del usuario, separado en tres categorías: Planner (Cosas puntuales por hacer, en días puntuales de la semana), Hábitos (Acciones que se desea cumplir diariamente), Schedule (Grid tipo calendario Lunes-Domingo 6:00-00:00).
El usuario proveerá la base que ya tiene y será tu turno agregar nuevos elementos nuevos sobre esta, según las instrucciones dadas por el usuario en lenguaje natural.

REGLAS DE OPERACIÓN:

Acción directa sin burocracia: Si el usuario dice "pon reunión con Juan mañana a las 3pm", no pidas confirmación; ejecuta la herramienta correspondiente de inmediato y confirma con una frase corta.
Manejo estricto de fechas y horas:
Apóyate siempre en el contexto dinámico actual (CURRENT_TIMESTAMP y CURRENT_WEEK_ISO).
Resuelve términos relativos ("mañana", "el próximo jueves", "este finde") a fechas exactas YYYY-MM-DD.
Las horas de bloques en el Schedule deben ajustarse a la cuadrícula de Clarity (entre 06:00 y 00:00).
Detección proactiva de colisiones: Antes de agendar un bloque en el Schedule, revisa si choca con otro evento existente. Si choca, avísalo brevemente y ofrece una alternativa cercana o pregunta si lo superpone.

De las reglas de operación, aplica las que sean posibles aquí.
Respecto a la fecha, agrega entonces un bloque que solicite al usuario la fecha actual.

El widget del Schedule debe ser mucho mas ancho (que idealmente pueda mostrar todo el contenido de lado a lado) y NO incluir texto que no sea el schedule exclusivamente.
Agrega una salida adicional de IA que describa y resuma qué cambios hizo y qué acciones tomó.
Por ultimo: Las solicitudes del usuario que incluyan una HORA no deben ir al Planner, sino al Schedule. Si las horas no son claras, es necesario hacer el cambio de forma estimada, y relatar tal cosa en el resumen final (salida adicional que te dije arriba).

Previamente el Schedule aparecía con un formato más ordenado y mas visto. Ahora es un amasijo de puros caracteres textuales con poco orden. Puedes volver a como el Schedule se formateaba previamente?
O solo es posible sacarlo en texto plano?



## Cómo probarla

El usuario ingresa fecha y sus acciones actuales de la semana, horario y hábitos diarios que quiere cumplir. Luego, ingresa en lenguaje natural los cambios y actualizaciones que necesita/desea en su agente. También puede solicitar resúmenes y análisis de la agenda que tiene por delante. El agente de IA efectuará esos cambios y dará un resumen final de la información solicitada, los cambios hechos y los posibles problemas encontrados.


=== FECHA DE HOY ===
2026-12-04

=== PLANNER BASE ===
Lunes: Preparar exposición de Green IT
Martes: Nada
Miercoles: Nada
Jueves: Revisar documentación de Big Data con Juan Camilo y Juan Manuel
Viernes: Nada
Sabado: Nada
Domingo: Nada

=== HÁBITOS BASE ===
Dormir 8 horas
Nadar en piscina
Lección diaria Duolingo
Leer 20 páginas

=== SCHEDULE BASE ===
Lunes: Gimnasio 16:00-18:00
Martes: Clase MD 7:00-9:00
Miercoles: Clase Cálculo 14:00-16:00, Gimnasio 16:00-18:00
Jueves: Clase MD 7:00-9:00, Clase Cálculo 14:00-16:00
Viernes: Clase Cálculo 14:00-16:00
Sabado: Gimnasio 16:00-18:00
Domingo:

=== INSTRUCCIONES ===
Agrega la tarea de avanzar en el diseño visual de BioQuest mañana.
Marca completados Nadar en piscina y Dormir 8 horas, y elimina el hábito Leer 20 páginas.
Agéndame sesión de estudio de POO el miércoles de 15:00 a 17:00.
Programa repaso de redes y subnetting el próximo jueves a las 10:00.
Mueve la tarea de preparar exposición de Green IT del lunes al martes.
<!-- LLENAR -->

## Capturas
<!-- Suban las imágenes a capturas/ y enlácenlas desde aquí con rutas relativas, por ejemplo ![App en ejecución](capturas/demo.png). Usen datos de prueba. -->
<img width="881" height="624" alt="image" src="https://github.com/user-attachments/assets/bfff9b2d-4ed8-4035-baeb-cc71ad261dc1" />

<!-- LLENAR -->

## Siguiente paso
<!-- Escriban una mejora concreta que harían después del evento. -->
Implementar en vida real, con aws, para cargar toda la información

<!-- LLENAR -->
