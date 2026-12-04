# Bitácora de uso de inteligencia artificial · CenfoPay

> Requisito del proyecto (criterio 5 de la rúbrica): documenta **cada** aporte de una
> herramienta de IA (ChatGPT, Claude, Copilot, Gemini, DiálogoX, etc.) y **cómo lo verificaste**.
> Nunca pegues en una IA secretos, tokens ni datos reales: en este curso solo existen datos de prueba.

| # | Fecha | Herramienta de IA | Semana / tarea | Qué le pediste (resumen del prompt) | Qué aportó | Cómo lo verificaste (prueba, escaneo, documentación oficial) | ¿Lo usaste? ¿Qué cambiaste? |
|---|-------|-------------------|----------------|-------------------------------------|------------|---------------------------------------------------------------|-----------------------------|
| 1 | Semana 2 | ChatGPT        |  Semana 2      | Error que presentaba a la hora de hacer el comando:  bash scripts/fijar-digestsh | Solucion al problema | Prueba de la solucion directamente en la terminal | Se cambia la linea digest="$(docker buildx imagetools inspect "$imagen" | awk '/^Digest:/ && !encontrado {print $2; encontrado=1}')" |

## Reflexión final (5-10 líneas)
- ¿En qué te ayudó la IA y en qué se equivocó?
Me ayudo a solucionar el problema que tuve en la semana 2 con el Dockerfile, no se equivoco debido a que se soluciono el pronlema.
- ¿Qué aprendiste a verificar que antes darías por bueno?
N/A