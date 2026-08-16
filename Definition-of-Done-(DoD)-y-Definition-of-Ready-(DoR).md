# Criterios de Aceptación Globales del Proyecto

Para garantizar la calidad técnica del MVP "Profile Manager" y mantener el estándar del marco de trabajo Scrum, el equipo ha definido los siguientes acuerdos de trabajo:

### Definition of Ready (DoR) - Definición de "Listo para iniciar"
Una Historia de Usuario (US) en nuestro Backlog solo puede moverse a la columna "Ready" o "In Progress" si cumple con lo siguiente:
1. **Formato:** Está redactada en formato Connextra (Como... quiero... para...).
2. **Criterios de Aceptación:** Tiene sus criterios divididos claramente en *Condición/Acción* y *Resultado Esperado*.
3. **Estimación:** Ha sido estimada en puntos de historia usando Planning Poker y la secuencia de Fibonacci.
4. **Viabilidad:** El equipo de desarrollo confirma que no hay bloqueos técnicos ni dependencias externas para empezar a programarla.

### Definition of Done (DoD) - Definición de "Terminado"
Una tarea solo puede moverse a la columna "Done" si cumple estrictamente con lo siguiente:
1. El código cumple con el 100% de los Criterios de Aceptación definidos en la tarjeta.
2. Si la tarea es un Requisito No Funcional (RNF), se comprobó que cumple con el atributo de calidad de la norma ISO 25010 (ej. pruebas de tiempo de respuesta o encriptación segura).
3. El código no expone secretos (API Keys, contraseñas) y se alineó a principios básicos de Clean Architecture y SOLID.
4. Se documentaron los prompts de IA utilizados durante el desarrollo de la tarea, en caso de haber aplicado Inteligencia Artificial generativa.