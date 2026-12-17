# Práctica Experimental N.° 8 — Manifiestos de Kubernetes

Repositorio con ejemplos declarativos YAML para el despliegue de una aplicación web empresarial en el namespace `empresa-prod`.

## Estructura del repositorio
- `namespace/namespace.yaml` — Aislamiento lógico del entorno productivo.
- `configmap/configmap.yaml` — Variables de configuración no confidenciales.
- `secret/secret.yaml` — Plantilla de credenciales (sin valores reales).
- `pvc/pvc.yaml` — Solicitud de almacenamiento persistente (20 GiB).
- `deployment/deployment.yaml` — Despliegue de la API REST backend con sondas y límites de recursos.
- `service/service.yaml` — Exposición interna estable (`ClusterIP`).
- `ingress/ingress.yaml` — Enrutamiento HTTP/HTTPS hacia los servicios (`/`, `/api`, `/files`).

## Orden sugerido de aplicación (entorno de pruebas)
```bash
kubectl apply -f namespace/namespace.yaml
kubectl apply -f configmap/configmap.yaml
kubectl apply -f secret/secret.yaml
kubectl apply -f pvc/pvc.yaml
kubectl apply -f deployment/deployment.yaml
kubectl apply -f service/service.yaml
kubectl apply -f ingress/ingress.yaml
```
## Diagrama de Arquitectura
![Arquitectura de Kubernetes](diagrama/Kubernetes%20Control%20Plane%20Architecture-2026-12-17-133654.png)