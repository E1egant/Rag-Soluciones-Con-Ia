# Revisión punto por punto: Evaluación Final Transversal (ISY0101)

Fuente: `EFT_ISY0101_Estudiante.pdf`. Estados: **Listo** (hecho y comprobado) ·
**Con observación** (hecho, con un límite) · **Falta (equipo)**.
No es una predicción de nota.

## Encargo (20 %)

| IE | Pide | Pond. | Estado | Evidencia / lo que falta |
|---|---|---|---|---|
| 1 | Prompts | 2 % | Listo | informe 2.1, `src/prompts.py` |
| 2 | RAG con fuentes internas y externas | 2 % | Con observación | funciona; la fuente externa son 3 fichas **simuladas** y el catálogo tiene 5 productos |
| 3 | Arquitectura con LLM, recuperación y contexto | 2 % | Con observación | figura 1; precisión 66,7 % en casos nuevos |
| 4 | Justificación de decisiones | 1 % | **Falta (equipo)** | informe 2.4: tabla preparada, columna y texto en amarillo |
| 5 | Agente con consulta, escritura y razonamiento | 2 % | Listo | 7 herramientas en LangGraph; reservas simuladas |
| 6 | Memoria y contexto | 2 % | Con observación | conversación de 14 turnos y sesión nueva; un formato suelto sin oferta pendiente deriva; la memoria corta no sobrevive al reinicio |
| 7 | Planificación y decisiones | 2 % | Listo | informe 3.3, replanificación probada |
| 8 | Documentación de la orquestación | 1 % | Listo | informe 3.4, figuras 1 y 2, README |
| 9 | Precisión, latencia, consistencia | 1 % | Con observación | completo en modo determinista; con LLM la muestra es pequeña (cuota 429) |
| 10 | Análisis de registros y trazas | 2 % | Listo | informe 4.2, `src/analisis.py`, dashboard |
| 11 | Seguridad y uso responsable | 2 % | Con observación | faltan cifrado, retención, límite de tasa, aviso de privacidad y supresión en logs/reservas |
| 12 | Mejoras basadas en datos | 1 % | **Falta (equipo)** | 6 propuestas con dato e indicador; fundamento y prioridad en amarillo |

## Defensa (80 %, individual)

| IE | Pond. | Preparado | Depende de cada uno |
|---|---|---|---|
| 1 | 10 % | lámina 4 | explicar los prompts |
| 4 | 10 % | láminas 2–4 | justificar las decisiones |
| 5 | 10 % | demo | ejecutarla y explicarla |
| 6 | 5 % | demo, sesión nueva | explicar ambas memorias |
| 7 | 10 % | demo, agotado | explicar la replanificación |
| 8 | 5 % | lámina 3 | recorrer la arquitectura |
| 9 | 5 % | láminas 6–8, dashboard | interpretar resultados |
| 11 | 5 % | lámina 9 | riesgos y dilemas éticos |
| 12 | 5 % | lámina 10 | defender las mejoras |
| 13 | 5 % | `GUIA_DEFENSA_EFT.md` | argumentar con evidencia |
| 14 | 5 % | — | lenguaje técnico |
| 15 | 5 % | preguntas de práctica | responder al docente |

## Aspectos formales

| Requisito | Estado |
|---|---|
| Informe académico con referencias, diagramas y tablas | Listo (9 páginas, `docs/informe_eft.docx`) |
| Informe en PDF | Re-exportar después de completar lo amarillo |
| Código en Jupyter/Colab | Listo: `notebooks/EFT_Elegant_Drops.ipynb`, ejecutado completo en una carpeta limpia (Windows). **Falta probarlo en Colab** |
| Prototipo funcional y dashboard para la defensa | Listo |
| Presentación | Listo: `docs/presentacion_eft.pptx` |
| Declaración y cita del uso de IA | Listo (informe 6); revisar que refleje lo que hicieron |
| Conclusiones sin IA | **Falta (equipo)** |
| Reflexión individual de cada integrante sin IA | **Falta (equipo)** |
| Análisis e ideas propios del equipo | **Revisar**: las secciones descriptivas, el análisis de registros y las propuestas son borrador hecho con IA; validarlos y reescribirlos con sus palabras |
| Datos del caso (1.376 productos, 73 marcas) y nombre del profesor | **Confirmar** |
| Subir PDF y notebook a AVA y enviar copia al docente | **Falta (equipo)** |

## Comprobaciones ejecutadas

- `python -m pytest tests -q`: 73 aprobadas.
- Notebook completo sin clave de API: pruebas, agente, evaluación, análisis y dashboard (HTTP 200).
- Evaluación: precisión 97,0 % (33 casos × 5) y 66,7 % en validación (12 casos).
- Corrida repetida con LLM: `data/evaluacion/llm_consistencia` (6 de 15 turnos con respaldo).
