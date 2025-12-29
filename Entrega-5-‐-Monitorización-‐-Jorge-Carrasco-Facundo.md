# Monitorización con Sentry y Grafana Cloud

El objetivo de esta práctica es monitorizar la salud del servicio de Estadísticas en tiempo de ejecución mediante Grafana Cloud. Grafana permite observar el comportamiento real del sistema, identificar problemas de rendimiento y evaluar la disponibilidad de los microservicios.

Como añadido, se ha configurado Sentry para poder capturar los errores en el funcionamiento de los microservicios.

## Enlaces

- Dashboard de Grafana Cloud: https://undersoundsestadisticas.grafana.net/public-dashboards/b60dffd9f88c4f2987ff837b9768b9c8?from=2025-12-29T18:00:00.000Z&to=2025-12-29T21:00:00.000Z&timezone=browser 

Rango horario para visualizar en el dashboard: 
```json
{
"from":"2025-12-29T18:00:00.000Z",
"to":"2025-12-29T21:00:00.000Z"
}
```

- Repositorio del proyecto (rama monitorización): https://github.com/UniExtremadura/undersounds_GPS2025_GA03_estadisticas/tree/monitorizacion

## Grafana Cloud

Para configurar Grafana, se instaló Alloy en el equipo local. El archivo de configuración incluye el usuario y la API key necesarios para recopilar métricas desde el Actuator del proyecto Spring Boot y enviarlas a Grafana Cloud.

<img width="1016" height="534" alt="captura-instalacion-alloy" src="https://github.com/user-attachments/assets/e4353400-5172-42c1-9af1-89bf3d142d74" />

<img width="803" height="785" alt="config" src="https://github.com/user-attachments/assets/8e26692b-52ad-4f0f-b9e0-37705918f905" />

Luego, se configuraron cuatro visualizaciones:
- Uso de CPU del proceso (process_cpu_usage)
- Memoria usada por la JVM (jvm_memory_used_bytes)
- Conexiones activas en HikariCP (hikaricp_connections_active)
- Requests por segundo (rate(http_server_requests_seconds_sum[5m]))

<img width="1610" height="656" alt="dashboard" src="https://github.com/user-attachments/assets/06c2d228-1139-4a3a-b585-e2b879f80318" />

Las visualizaciones permiten detectar cuellos de botella o anomalías en el rendimiento, facilitando el análisis de la salud del sistema y la toma de decisiones para su optimización.

## Sentry 

Sentry permite registrar automáticamente los errores en tiempo real y obtener información detallada sobre el contexto de cada fallo, incluyendo la pila de llamadas, el estado de las variables y el usuario afectado.

La configuración se realizó mediante la inclusión del SDK de Sentry en el proyecto y la definición del DSN en las propiedades de la aplicación. Una vez activado, Sentry comenzó a recopilar los errores generados durante la ejecución del microservicio y los envió al panel de control de Sentry, donde se pueden visualizar, filtrar y priorizar según la gravedad y la frecuencia.

<img width="1622" height="887" alt="sentry_error" src="https://github.com/user-attachments/assets/c7c36f82-3bf1-4881-84dc-2bde96986f14" />

Sentry mejora la capacidad de identificar, diagnosticar y resolver errores en producción de manera más rápida y eficiente, complementando el monitoreo de métricas proporcionado por Grafana Cloud.

Además, Sentry permite configurar alertas para recibir notificaciones por correo en caso de errores críticos.

<img width="848" height="619" alt="sentry_email" src="https://github.com/user-attachments/assets/7f9a2c5c-dec8-47f9-9068-43e1e9e02b78" />

## Conclusiones

La inclusión de las herramientas Grafana Cloud y Sentry en el proyecto permiten un monitoreo integral de la estabilidad y eficiencia del proyecto.

