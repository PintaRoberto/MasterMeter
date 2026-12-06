# AGENTS.md - Reglas del Proyecto MasterMeter (Node-RED)

## 1. Arquitectura y Entorno
- **Host / Servidor:** Ubuntu Server (`10.99.105.10`), contenedor Docker `nodered` (`nodered/node-red:latest-22`).
- **Directorio de trabajo:** `/var/lib/docker/volumes/iot-lab_nodered_data/_data` (mapeado a `/data`).
- **Stack tecnológico:** Node-RED (JavaScript ES6+ en nodos `function`), `uibuilder`, InfluxDB (consultas Flux sobre bucket `mi-bucket`), Grafana y Modbus TCP/RTU.
- **Restricción de lenguajes:** Prohibido introducir scripts en Python; toda la lógica debe resolverse nativamente en nodos de Node-RED (JavaScript), consultas Flux o configuraciones nativas de equipo.

## 2. Lógica de Calibración y Variables Globales
- **Variables de contexto global:**
  - `datos_equipo_preparado`: Objeto almacenado al confirmar el formulario del DUT (Device Under Test).
  - `test_running`: Booleano (`true` / `false`). Al guardar configuración del equipo debe permanecer en `false` hasta el arranque explícito de la corrida.
  - `corrida_actual`: Identificador/tag de la prueba activa para filtrado en InfluxDB (`tags.corrida`).
- **Temporización:** Respetar la ventana de estabilización de `2000 ms` antes de ejecutar los cálculos de volúmenes netos y error delta entre el caudalímetro patrón (Master) y el equipo bajo prueba (DUT).
- **Instrumentación soportada:** Micro Motion, Endress+Hauser Promass 3000, Yokogawa Rotamass y Krohne.

## 3. Convenciones de Edición y Despliegue
- **Integridad de `flows.json`:** Nunca regenerar ni reordenar todo el archivo `flows.json`. Modificar únicamente los nodos específicos solicitados, preservando exactamente sus `id`, `z` (tab), coordenadas (`x`, `y`) y arreglos de conexiones (`wires`).
- **Validación post-edición:** Tras cualquier cambio en `flows.json` o `settings.js`, ejecutar el siguiente comando para recargar los flujos en caliente sin interrumpir el servicio:
  ```bash
  curl -X POST http://localhost:1880/flows \
    -H "Content-Type: application/json" \
    -H "Node-RED-Deployment-Type: reload"
  ```
  Esto permite que los cambios se apliquen inmediatamente sin necesidad de reiniciar el contenedor Docker.
- **Control de versiones:** No modificar ni incluir en commits `flows_cred.json`, `node_modules/` ni archivos `.backup`.