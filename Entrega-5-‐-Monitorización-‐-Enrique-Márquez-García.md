# Entrega 5 – Monitorización

**Enrique Márquez García**

## 1. Introducción

El objetivo de esta práctica es monitorizar el comportamiento del sistema en tiempo de ejecución, complementando las prácticas anteriores. La monitorización permite observar el consumo de recursos, la carga del servicio y el rendimiento ante tráfico real, aspectos fundamentales para evaluar la salud del sistema en producción.

Para esta práctica se ha utilizado Grafana Cloud como plataforma de monitorización, integrando uno de los microservicios del proyecto y visualizando métricas relevantes mediante un dashboard.

## 2. Microservicio monitorizado

En este caso se ha monitorizado el microservicio de Usuarios y Autorización, por ser un componente central del backend y estar involucrado en la gestión de accesos y autenticación.

**Repositorio:** [UniExtremadura/undersounds_GPS2025_GA03_usuarios_y_autorizacion](https://github.com/UniExtremadura/undersounds_GPS2025_GA03_usuarios_y_autorizacion)

**Rama utilizada:** main

## 3. Configuración de la monitorización

El microservicio expone métricas en el endpoint `/metrics` mediante un exporter compatible con Prometheus (Flask Prometheus exporter). Estas métricas incluyen información del proceso, consumo de recursos y peticiones HTTP.

Para la recogida y envío de métricas se ha utilizado Grafana Alloy, instalado como servicio en un entorno Windows. Alloy se encarga de:

- Scrapear periódicamente el endpoint `http://localhost:8080/metrics`
- Reenviar las métricas a Grafana Cloud Prometheus mediante el mecanismo de `remote_write`

Una vez configurado Alloy, se verificó en Grafana Cloud (sección Explore) que las métricas llegaban correctamente, comprobando que el servicio aparecía activo (`up = 1`) y que el job asignado era `prometheus.scrape.usuarios_service`.

<img width="1534" height="866" alt="image" src="https://github.com/user-attachments/assets/b4dc3e89-ab3a-491f-93fa-77fc0f2111d2" />

## 4. Dashboard de Grafana Cloud

Se ha creado un dashboard específico para esta práctica con las siguientes características:

- **Nombre del dashboard:** Entrega 5
- **Rango temporal utilizado:** Last 24 hours
- **Dashboard público:** Sí

El dashboard ha sido publicado para permitir su visualización sin autenticación, cumpliendo con los requisitos del enunciado.

**URL pública del dashboard:**
https://emgbb16.grafana.net/public-dashboards/9a2ffa5b4bbe4ff893f7e42a69e90be4

<img width="1612" height="86" alt="image" src="https://github.com/user-attachments/assets/78aafddf-fe3d-4417-84fd-bba1f9b83a4e" />

## 5. Métricas y visualizaciones configuradas

El dashboard incluye cuatro visualizaciones independientes, cada una centrada en un aspecto relevante del estado del microservicio.

### 5.1 Uso de CPU del proceso

Se monitoriza el consumo de CPU del proceso del microservicio mediante la siguiente consulta PromQL:

```promql
irate(process_cpu_seconds_total{job="prometheus.scrape.usuarios_service"}[5m])
```

### 5.2 Memoria RAM utilizada

Se muestra la memoria residente utilizada por el proceso del microservicio:

```promql
process_resident_memory_bytes{job="prometheus.scrape.usuarios_service"}
```

### 5.3 Requests por segundo

El exporter de Flask no expone una métrica `*_total` clásica para peticiones HTTP. Por este motivo se utiliza el contador del histograma de duración de peticiones (`_count`) para calcular el número de solicitudes por segundo.

```promql
sum(rate(flask_http_request_duration_seconds_count{job="prometheus.scrape.usuarios_service"}[5m]))
```

### 5.4 Latencia p95

Para analizar el rendimiento del servicio, se calcula la latencia en el percentil 95 a partir del histograma de duración de peticiones HTTP:

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(flask_http_request_duration_seconds_bucket{job="prometheus.scrape.usuarios_service"}[5m])
  )
)
```

<img width="1618" height="682" alt="image" src="https://github.com/user-attachments/assets/334b5901-aa59-4fac-9f85-05b5d4962d09" />

## 6. Generación de tráfico

Para validar la monitorización se ha generado tráfico manual contra el microservicio mediante peticiones HTTP repetidas. Durante este proceso se observaron variaciones en las métricas de CPU, memoria, requests por segundo y latencia, confirmando que el dashboard refleja actividad real del servicio.

## 7. Conclusiones

Mediante la integración de Grafana Cloud y Grafana Alloy se ha conseguido una monitorización efectiva del microservicio de Usuarios y Autorización. El dashboard permite observar el consumo de recursos, la carga del servicio y su rendimiento ante tráfico real, proporcionando una visión clara del estado del sistema en tiempo de ejecución.