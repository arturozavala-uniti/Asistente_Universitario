# Asistente_Universitario
Asistente_Universitario
un Asistente Universitario de Atención a Estudiantes basado en Llama-3.2-1B-Instruct, corriendo en Google Colab con GPU T4.

El objetivo es orientar de forma rápida y estructurada sobre trámites escolares frecuentes como accesos, constancias, bajas, pagos o becas— sin inventar fechas ni datos privados.

Para lograrlo combiné tres decisiones técnicas del Módulo 1:

Prompting: usé un system prompt con rol institucional y la plantilla oficial de chat (apply_chat_template) exigiendo pasos accionables y cero alucinaciones.

RAG: implementé un recuperador ligero con TF-IDF y similitud del coseno sobre una base documental de lineamientos universitarios, ahorrando VRAM en la T4 para que el modelo base no dependa solo de su memoria interna.

Fine-tuning con QLoRA: cuantizamos el modelo en 4 bits (NF4) y entrenamos un adaptador LoRA sobre menos del 1% de los parámetros. Con esto pasamos de respuestas largas que se cortaban a la mitad en el modelo base, a respuestas consistentes con saludo, tres pasos claros y pregunta de seguimiento.
