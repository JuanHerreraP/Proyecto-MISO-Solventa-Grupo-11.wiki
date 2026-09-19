# Reporte de Experimento de Capacidad y Escalabilidad: EC03

**Fecha:** 19 de septiembre de 2026  
**Proyecto:** Sistema de Cotización y Perfilamiento  
**Autor:** Juan Esteban Herrera Polania  
**Estado:** No Exitoso (Límite de Capacidad Alcanzado) — *Requiere Rediseño Arquitectónico*

---

## 1. Objetivo del Experimento
Validar si la arquitectura actual basada en contenedores desplegados en **AWS ECS Fargate** puede soportar una rampa de carga masiva correspondiente al objetivo del experimento **EC03**:

* **Throughput Objetivo:** 50,000 peticiones/minuto (~834 req/s).
* **Criterio de Latencia:** p95 $\le 1.0$ segundo en respuestas exitosas.
* **Criterio de Escalabilidad:** Autoescalado dinámico de tareas ($\le 60$s) hasta un máximo de 20 tareas.
* **Tolerancia a Errores:** `http_req_failed < 1%`.

---

## 2. Setup del Experimento

### 2.1. Arquitectura Evaluada
* **Topología:** Microservicios co-ubicados en la misma definición de tarea (*Task Definition*) de AWS ECS Fargate, comunicados internamente vía `localhost`:
  * `costo` (Rating/Cotización - expuesto al ALB)
  * `perfilamiento` (`:8000`)
  * `open-finance` (`:8001`)
  * `open-data` (`:8002`)
* **Infraestructura:**
  * **AWS ECS Fargate:** Asignación inicial de 1 vCPU / 2 GB RAM por tarea.
  * **Application Load Balancer (ALB):** Integrado con ECS Target Group para balanceo dinámico en capa 7.
  * **Auto Scaling:** Política basada en Target Tracking sobre el promedio de uso de CPU (`ECSServiceAverageCPUUtilization` al 60%).
* **Stack de Aplicación:**
  * Framework: **FastAPI**
  * Servidor ASGI: **Uvicorn** (`--workers 2`, `--backlog 4096`)
  * Cliente HTTP Interno: **`httpx.AsyncClient`** persistente con reutilización de pool de sockets TCP.

### 2.2. Herramienta de Pruebas de Carga
* **Herramienta:** `k6`
* **Executor:** `ramping-arrival-rate`
* **Escenario:**
  * Rampa progresiva de 500 req/min (8.3 req/s) a 50,000 req/min (833.3 req/s) en un intervalo de 5 minutos y 30 segundos.
  * Carga máxima simultánea: 3,000 VUs (*Virtual Users*).

---

## 3. Resultados Obtenidos

| Métrica | Objetivo EC03 | Resultado Obtenido | Estado |
| :--- | :--- | :--- | :--- |
| **Throughput Máximo** | ~834 req/s | **239.57 req/s** | ❌ Falló |
| **Tasa de Error (`http_req_failed`)** | $< 1.0\%$ | **88.27%** (74,199 / 84,054) | ❌ Falló |
| **Latencia p95 (Global)** | $\le 1.0\text{ s}$ | **11.59s** | ❌ Falló |
| **Latencia p95 (Respuestas 200/201)**| $\le 1.0\text{ s}$ | **8.53s** | ❌ Falló |
| **Escalado de Tareas** | Hasta 20 Tareas | Capped en **10 Tareas** | ❌ Falló |

### Resumen de Ejecución en k6
```text
checks_total.......: 84054   239.577318/s
checks_succeeded...: 11.72%  9855 out of 84054
checks_failed......: 88.27%  74199 out of 84054

✓ Estado 201 o 200 (Cotización exitosa): 11% — ✓ 9855 / ✗ 74199

CUSTOM
latencia_cotizacion............: avg=6.37s  med=6.81s max=16.46s p(90)=10.67s p(95)=11.59s

HTTP
http_req_duration..............: avg=6.37s  med=6.81s max=16.46s p(90)=10.67s p(95)=11.59s
  { expected_response:true }...: avg=4.58s  med=4.41s max=15.47s p(90)=7.30s  p(95)=8.53s
http_req_failed................: 88.27%    74199 out of 84054
http_reqs......................: 84054    239.577318/s

EXECUTION
dropped_iterations.............: 116825   332.983799/s