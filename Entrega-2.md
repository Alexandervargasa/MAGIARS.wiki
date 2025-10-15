
1. **Complejidad del backlog subestimada inicialmente**
   - El análisis del Cono de la Incertidumbre reveló que el 44.1% del esfuerzo se concentra en dos historias de alta complejidad técnica (HU-06F y HU-20NF), lo que representa un riesgo significativo para un solo sprint. Esta concentración evidencia la necesidad de mejorar la descomposición de historias grandes en tareas más manejables.

2. **Importancia de la claridad en los requisitos**
   - El 57.6% del sprint presentó incertidumbre media o alta de negocio, lo que dificultó el inicio de algunas implementaciones. Las historias con baja incertidumbre (42.4%) fueron las que avanzaron más ágilmente, confirmando que el refinamiento previo es crítico para la velocidad de desarrollo.

3. **Arquitectura modular facilita el desarrollo paralelo**
   - La separación clara entre frontend (React) y backend (Node.js + Express) con API REST permitió que diferentes miembros del equipo trabajaran simultáneamente sin conflictos. La estructura por componentes en React y por capas en el backend mejoró la organización del código.

4. **Impacto de la salida de un miembro del equipo**
   - La retirada de un integrante durante el Sprint 1 generó un reajuste en la distribución de tareas y evidenció la importancia de la documentación del código y las decisiones técnicas. La falta de documentación inicial dificultó el traspaso de conocimiento.

5. **Necesidad de priorización más agresiva**
   - Con 59 story points totales y una velocidad promedio de 20 SP/sprint, el backlog del Sprint 2 representa aproximadamente 3 sprints de trabajo. Esto confirma la necesidad de priorizar funcionalidades de mayor valor y menor riesgo al inicio.

6. **Beneficio de las historias pequeñas (quick wins)**
   - Las 4 historias de tamaño Small (HU-08F, HU-12F, HU-15F, HU-16F) con 20 SP totales y baja complejidad permitieron generar avances tangibles rápidamente, manteniendo la motivación del equipo y demostrando progreso al Product Owner.

7. **Integración con APIs externas requiere planificación adicional**
   - Las historias que involucran integración con redes sociales (implícitas en HU-06F y potencialmente en HU-20NF) requieren tiempo adicional para entender la documentación de las APIs, manejar rate limits, y gestionar autenticación. Este aspecto debe considerarse en futuras estimaciones.

8. **Importancia del control de versiones y gestión de ramas**
   - El uso de Git con estrategia git-flow permitió trabajar en múltiples funcionalidades simultáneamente sin afectar la rama principal. Sin embargo, la falta de pull requests formales al inicio generó algunos conflictos que pudieron evitarse.

---