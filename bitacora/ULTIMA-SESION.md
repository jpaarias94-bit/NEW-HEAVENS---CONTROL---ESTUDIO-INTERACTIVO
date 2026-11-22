# ÚLTIMA SESIÓN — lo que debe leer la sesión nueva

> Este archivo SIEMPRE refleja la sesión más reciente. Ahora contiene la **Sesión 03**.
> Léelo completo y continúa desde los pendientes. Historial completo en `bitacora/HISTORICO.md`.

## Preferencias (recordar siempre)
- Español. **NO NARRAR** pasos internos; solo resultado final + acciones a ejecutar.
- Antes de cambios grandes: opciones y validar. Simulacro HTML antes de código («genera código»).
- La Carta Gantt está compartida con link: **no poner datos sensibles** (conducta, medidas, contraseñas, nombres de compañeros).

# Sesión 03 — 30-oct-2026 al 22-nov-2026

**Usuario:** Juan · **Rama:** `claude/gas-project-review-o399mb`
**Cierre:** pedido por el chat «Gestión de proyectos» (autorizado en CLAUDE.md).

## Cambio importante
- **Emmanuel pasó al 4° básico C** (profesor jefe **Enrique Saavedra**, Classroom «Panel informativo 4to C»). Antes 4° B (Marynés Guíñez).
  Los Classroom del 4° B siguen llegando: sirven de referencia de contenidos, pero **las fechas que mandan son las del 4° C**.
- Inglés 4° C: Hilda Ferrufino. Ed. Física 4° C: Patricio Cornejo (no usa Classroom; certificados por correo).
- Juan no está en el grupo de apoderados del 4° C: pedir al profesor jefe que lo incorpore.

## Artefactos (claude.ai, no están en GitHub; editar republicando sobre la misma URL)
| Artefacto | URL | Estado al cierre |
|---|---|---|
| Carta Gantt | https://claude.ai/artifact/3uuSh2dqogRP7N74yrP4kx | v29, correos hasta 22-nov. Distingue 4° C / 4° B, horario 4° C, oculta lo pasado. Pública por link: sin datos sensibles ni nombres de compañeros. |
| Repaso Club de los Raros (Lenguaje, lectura mensual) | https://claude.ai/artifact/1FkqXcbZzM65EaMGYozggd | Hecho con el libro real (OCR página por página). Datos de oro, 19 capítulos, personajes, Desafío experto (30) y Examen Leyenda (35, sin ayudas, 45 s). Prueba rendida mar 17-nov; falta la nota. |
| Lab de la Materia (Ciencias) | https://claude.ai/artifact/N8cvn7UxkCGgotfYPkqNaN | v3 para la prueba del **mar 24-nov**: + Termómetro de cambios de estado, lecciones de cambios de estado e instrumentos, juegos nuevos, simulacro 26 preg (6 partes), ejemplos frío/calor en el simulador. |
| Metalófono Jingle Bells (Música) | https://claude.ai/artifact/ECauWzrqx3eFDG1AgvjFhE | 25 barras igual al de Emmanuel, guía del profe TAL CUAL (plain = mitad derecha desde Sol del medio; REMA/MIMA = grandes; MIMENOR = Mi pequeño; FA# azul), modo grande a pantalla completa, prueba con nota. Duda abierta: "MI" sin MA en estrofa frases 6-7 (puse Mi grande). |
| Mate en Movimiento (Matemática) | https://claude.ai/artifact/B5VzYQLfoiMbXMMsYzaZWb | Transformaciones isométricas + operaciones, simulacros y prueba final. |
| Lector Detective (Lenguaje comprensión) | https://claude.ai/artifact/2knfyNJ2Ea7KftYpwxcXvW | 2 simulacros (SIM, SIM2). |
| Simulacro Lector del Club | https://claude.ai/artifact/9t1CiyiBxdWBMJreEA3fjT | Plan de lectura por fecha + lectura en voz alta + preguntas por día. **Espera «genera código»** para integrarlo al Repaso (el PDF del libro se carga local, no se publica). |
| Telón Arriba, Geo Repaso, Simulador Classroom | ver sesión 02 | Sin cambios. |

En el repo: `simulacros/Simulacro_Lenguaje_1_nivel_prueba.pdf` y `_2_nivel_dificil.pdf` (comprensión lectora, corregidos con nota).
Entregado por chat (no en repo): plantilla Word/PDF de Inglés con 2 imágenes de 8 × 8 cm (afiche del vie 20-nov).

## Fechas clave (al 22-nov)
| Fecha | Curso | Qué |
|---|---|---|
| Lun 23 – vie 27 | 4° C | **Música**: canción navideña en metalófono (voluntarios antes). App Metalófono. |
| Mar 24 | 4° C | **Ciencias**: estados de la materia (materia, masa, volumen; comprimir/fluir; partículas; cambios de estado con temperatura; instrumentos). Fuerzas NO entra. App Lab de la Materia. |
| Mié 25 | 4° B (ref.) | Historia: prueba escrita de derechos humanos en general. |
| Jue 26 | 4° C | **Cs. Sociales**: los derechos del niño. |
| Mar 24 | 4° B (ref.) | Matemática: síntesis del año (ángulos págs. 156-171; opuestos iguales, en línea recta suman 180°). |
Ya rendidas: lectura mensual 17-nov, Interculturalidad 19-nov, Inglés sumativa 3 (afiche) 20-nov, Matemática análisis de datos 20-nov. Notas aún no informadas.

## Decisiones y aprendizajes
- Formato de apps: Aprende / Entiende / Repasa / Simulacro con nota 1,0–7,0 (exigencia 60 %). Probar con Playwright en 390 px: todo bien 7,0, todo mal 1,0, sin scroll horizontal.
- Para libros escaneados: OCR con tesseract-ocr-spa (OMP_THREAD_LIMIT=1, -P 4). Leer el libro real; no fiarse de reseñas web (traían errores: ilustrador y personajes).
- No dibujar ni buscar imágenes de personajes con derechos (Marvel, etc.): si Juan las aporta, se maquetan.
- Regla de Juan: simulacro HTML antes de código; no narrar.

## Pendiente al cierre
1. Notas: lectura mensual (Club de los Raros), Inglés, Matemática análisis de datos.
2. Ciencias mar 24: Emmanuel hace 2 simulacros el lunes (meta 6,0+).
3. Música 23-27: practicar Jingle Bells con la app sin luces a 60 pulsos. Confirmar con el profe la duda del "MI" (estrofa frases 6-7).
4. Cs. Sociales jue 26 (derechos del niño): se puede armar app de estudio si Juan lo pide.
5. Lector del Club: espera «genera código».
6. Pedir al profesor jefe la incorporación al grupo de apoderados del 4° C.
7. App Apps Script (P2/P3): sin cambios esta sesión.
