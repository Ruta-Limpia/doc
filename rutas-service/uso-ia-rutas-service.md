Uso de IA · Aleen San Martin (rutas-service)

Asignatura: JVY0101 · Evaluación Parcial 3
Proyecto: RutaLimpia · Grupo 2

*Resumen general del uso de inteligencia artificial*

1) Usé ChatGPT para revisar la integración de Rutas con Flota y los demás microservicios, diagnosticar problemas de ejecución y preparar el despliegue y la demostración. Contrasté las sugerencias con el código y los resultados que obtuve en mi entorno.

2) Revisar la consulta de disponibilidad de camiones al crear una hoja e identificar posibles problemas de implementación de las hojas de ruta. Todas las pruebas y verificaciones fueron hechas por mi en Postman.

3) Docker y MySQL. Use la Ia para revisar la configuración de Compose y orientar el diagnóstico de problemas de arranque. Posteriomente levanté Rutas y MySQL con Compose y revisé el estado y los logs de los contenedores.

4) CI/CD y AWS use la IA para orientarme en el proceso como una capa extra de prevencion en caso de cometer errores. Interpretar las verificaciones del PR y los jobs de compilación, pruebas, publicación y despliegue.
Yo fusioné el PR #4 y comprobé los cuatro jobs en GitHub Actions. En EC2 confirmé que el stack usaba la imagen del commit 354144f.

5) Docker Swarm. le pedí a la IA prepararme los comandos de escalamiento y verificación. Luego me encargué de escalar las rutas de dos a tres réplicas, comprobé su distribución y salud desde AWS y volví a dos réplicas.



*Ejemplos textuales de prompts*


1) Docker Compose y arranque de MySQL

"Estoy levantando rutas-service y MySQL con Docker Compose, pero estoy teniendo problemas para conectar ¿Cómo puedo distinguir si MySQL todavía está iniciando o si rutas-service tiene mal configurada la conexión?"

2) Integración con Flota

"vuelvo a subirte los microservicios de flota y rutas. Necesito verificar que rutas-service no tenga errores y que consuma correctamente la api de flota"

3) Registro del avance en GitHub

"necesito que me ayudes a hacer un buen commit (con comentario descriptivo por ejemplo) de los avances que hice hasta ahora (como se ve en la imagen), antes de continuar con el proyecto, para que asi se note un avance progresivo"

4) Confirmación de la imagen desplegada en EC2

"GitHub Actions publicó en ECR la imagen de rutas-service del commit 354144f ¿Cómo compruebo desde el manager de Swarm en EC2 qué imagen está usando el servicio del stack y si corresponde a ese commit?"



*Cómo validé los resultados*

1. Docker Compose y arranque de MySQL. Levanté rutas-service y MySQL con Docker Compose. Revisé el estado y los logs de ambos contenedores para comprobar si MySQL ya estaba listo y si rutas-service lograba conectarse a la base de datos.

2. Integración con Flota. Levanté flota-service con su base de datos y probé en Postman la creación de la primera parada. El POST devolvió la parada con folio RL-DEMO-1003, orden 1 y estado PENDIENTE.

3. Con ese resultado comprobé que el flujo de creación funcionó con Flota activo.

4. Registro del avance en GitHub. Usé la sugerencia de la IA como base para redactar un mensaje que describiera los cambios de esa etapa.

5. El historial de commits del repositorio permite comprobar cómo quedó registrado ese avance.

6. Confirmación de la imagen desplegada en EC2. Desde el nodo manager de Docker Swarm revisé la imagen que usaba el servicio rutas-service. Comparé su etiqueta con la publicada en Amazon ECR por GitHub Actions y confirmé que el stack estaba ejecutando la imagen correspondiente al commit 354144f.
