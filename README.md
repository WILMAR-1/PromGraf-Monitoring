# PromGraf-Monitoring

Este repositorio contiene los archivos `docker-compose.yml` y `prometheus.yml` necesarios para configurar una pila de monitoreo básica usando:

*   **Prometheus:** Un potente sistema de monitoreo de código abierto.
*   **Grafana:** Una aplicación web de análisis y visualización interactiva de código abierto.
*   **Node Exporter:** Un exportador de Prometheus para métricas de hardware y sistema operativo expuestas por kernels de Unix.

## Primeros pasos

Para poner en marcha esta pila de monitoreo, sigue estos pasos:

1.  **Clona este repositorio:**
    ```bash
    git clone https://github.com/YOUR_USERNAME/PromGraf-Monitoring.git
    cd PromGraf-Monitoring
    ```
2.  **Inicia los servicios:**
    ```bash
    docker-compose up -d
    ```
3.  **Accede a Prometheus:**
    Abre tu navegador web y ve a `http://localhost:9090`.

4.  **Accede a Grafana:**
    Abre tu navegador web y ve a `http://localhost:3001` (nota: el puerto 3000 podría estar en uso, por lo que está configurado en 3001).
    Inicia sesión con `admin`/`admin`.

5.  **Configura Prometheus como fuente de datos en Grafana:**
    *   En Grafana, ve a Configuración -> Fuentes de datos -> Añadir fuente de datos -> Prometheus.
    *   Establece la URL en `http://prometheus:9090`.
    *   Guarda y prueba la conexión.

6.  **Crea un panel de control en Grafana:**
    *   Crea un nuevo panel de control y añade paneles utilizando consultas de Prometheus (por ejemplo, `node_cpu_seconds_total`, `node_memory_Active_bytes`).

## Estructura del proyecto

*   `docker-compose.yml`: Define los servicios (Prometheus, Grafana, Node Exporter) y sus configuraciones.
*   `prometheus.yml`: Archivo de configuración de Prometheus, especificando los objetivos de raspado.
*   `README.md`: Este archivo, que proporciona una visión general e instrucciones.

---
*Creado por Gemini CLI*
