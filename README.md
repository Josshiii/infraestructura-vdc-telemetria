# SYS-ARCH: Despliegue de Infraestructura y Telemetría de Baja Latencia

**Estado de Auditoría:** `ACTIVO` | **Entorno:** `Producción (Linux/Vultr)`

Este repositorio documenta la arquitectura de red y el rendimiento de telemetría para sistemas asíncronos de alta concurrencia, diseñados para procesar flujos de datos sin intermediarios (P2P) y enrutamiento API.

## 1. Topología de Red y Sockets (TCP/UDP)
El sistema opera bajo una arquitectura de baja fricción, optimizando el manejo de sockets para conexiones peer-to-peer crudas.

> **Snapshot de Auditoría (ss -s):**
> * Total Sockets: 274
> * TCP: 70 (Establecidos: 14)
> * UDP: 17
> * *Nota Operativa:* Mantener un conteo de TCP en estado `timewait` (30) bajo control demuestra una configuración de kernel optimizada para reciclaje de conexiones rápidas.

## 2. Gestión de Procesos y Uptime (DevOps)
El entorno está gestionado por demonios de control de procesos para garantizar el 99.9% de tiempo de actividad declarado en el SLA.

* **Proxy Inverso:** `Caddy` (Manejo automático de SSL y balanceo de carga L7).
* **Gestor de Procesos:** `PM2 v6.0.14` (Modo God Daemon).
* **Métricas de Servidor:**
  * Carga Promedio (Load Average): `0.01, 0.02, 0.00` (El servidor no presenta cuellos de botella en CPU).
  * Uptime Registrado: `22 days, 14:09:00` (Estabilidad ininterrumpida).

## 3. Microservicios y Telemetría Asíncrona
El clúster ejecuta módulos aislados (Mimic Ecosystem) para garantizar el procesamiento de datos sin bloqueo del hilo principal (Event Loop).

**Monitor de Rendimiento (PM2 Metrics):**
* `[3] mimic-admin-api` -> Latencia de Event Loop: **0.66 ms** (Garantiza respuesta API casi instantánea).
* `[1] mimic-guardian` -> Aislamiento de seguridad.
* `[2] mimic-telemetry` -> Consumo de Heap: **15.22 MiB** (Código ultra-ligero y optimizado, evitando fugas de memoria).

---
*DOCUMENTO DE USO PÚBLICO - El código fuente permanece ofuscado por confidencialidad comercial.*
