
cat > README.md <<'EOF'
# PanamaLogistica

API REST desarrollada con Flask para el proyecto PanamaLogistica. Este proyecto utiliza Docker, GitHub Actions y Kubernetes para automatizar pruebas, construcción y despliegue.

## Tecnologías utilizadas

- Python
- Flask
- Docker
- Kubernetes
- Minikube
- kubectl
- GitHub Actions
- GitHub Container Registry (GHCR)

## Requisitos

- Python 3
- Docker
- kubectl
- Minikube
- Git

## Ejecución local

Activar el entorno virtual e instalar las dependencias:

```bash
source .venv/bin/activate
pip install -r requirements.txt
```

Ejecutar las pruebas:

```bash
pytest -v
```

## Imagen Docker

La imagen del proyecto está publicada en GitHub Container Registry:

```text
ghcr.io/luz014/panamalogistica:v2.0
```

Digest utilizado:

```text
sha256:dca1ffa789104668129f8dbbe84b2191c4321c699f8fc9d33dfa39e55a915d01
```

## Despliegue en Kubernetes

Iniciar Minikube:

```bash
minikube start
```

Aplicar los manifiestos:

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

Comprobar el despliegue:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
kubectl get endpoints
```

Verificar el estado del Deployment:

```bash
kubectl rollout status deployment/panamalogistica
```

## Acceso a la API

Crear un túnel hacia el servicio:

```bash
kubectl port-forward service/panamalogistica 8081:80
```

Mantener ese comando ejecutándose en una terminal y abrir otra para realizar las pruebas:

```bash
curl http://localhost:8081/
curl http://localhost:8081/health
```

Respuestas esperadas:

**Ruta principal `/`:**

```json
{
  "empresa": "PanamaLogistica",
  "estado": "activo",
  "version": "2.0"
}
```

**Ruta `/health`:**

```json
{
  "status": "ok"
}
```

## Diagnóstico

Consultar los recursos:

```bash
kubectl get all
kubectl get pods -o wide
kubectl describe deployment panamalogistica
kubectl get events --sort-by=.metadata.creationTimestamp
```

Consultar los registros de un Pod:

```bash
kubectl logs nombre-del-pod
```

## Semana 10 - Despliegue en Kubernetes

Durante esta etapa se realizó:

- Despliegue de la aplicación en Kubernetes.
- Configuración de dos réplicas.
- Publicación de la imagen en GHCR.
- Configuración del Service para acceder a la aplicación.
- Verificación de los endpoints `/` y `/health`.
- Comprobación del estado de los Pods y del Deployment.

Evidencias:

```text
evidencias/semana10/
```

## Semana 11 - Escalado, monitoreo y recuperación

### 1. Línea base

Se registró el estado inicial del clúster y de la aplicación:

- Contexto: minikube.
- Namespace: default.
- Deployment: panamalogistica.
- Réplicas iniciales: 2.
- Imagen: ghcr.io/luz014/panamalogistica:v2.0.

### 2. Escalado

Se aumentó el Deployment de dos a tres réplicas:

```bash
kubectl scale deployment panamalogistica --replicas=3
kubectl rollout status deployment/panamalogistica
kubectl get pods -l app=panamalogistica
```

Se verificó que las tres réplicas estuvieran disponibles y se repitieron las pruebas HTTP.

### 3. Monitoreo

Se realizaron dos observaciones del estado de los Pods, registrando:

- Estado de cada Pod.
- Disponibilidad.
- Reinicios.
- Eventos del clúster.

El comando `kubectl top pods` no pudo ejecutarse porque la Metrics API no estaba disponible en Minikube. Esta limitación quedó documentada y se utilizaron los estados, eventos y pruebas HTTP para verificar el funcionamiento.

### 4. Incidente controlado

El 3 de diciembre de 2026 se eliminó intencionalmente un Pod del Deployment:

```bash
kubectl delete pod panamalogistica-575ff6b5f8-lgwnr
```

Kubernetes creó un Pod de reemplazo automáticamente. En la primera observación del seguimiento, el nuevo Pod ya aparecía en estado Running y Ready.

No se registró el instante exacto en que alcanzó el estado Ready, por lo que no se establece un tiempo de recuperación exacto.

Se verificaron los eventos, el estado del Deployment y las respuestas HTTP de la aplicación.

### 5. Restauración

Después de las pruebas se restauró el Deployment a dos réplicas:

```bash
kubectl scale deployment panamalogistica --replicas=2
kubectl rollout status deployment/panamalogistica
kubectl get deployments
kubectl get pods
```

Estado final esperado:

- Deployment: 2/2 réplicas disponibles.
- Pods: 2/2 Running y Ready.
- Servicio: disponible.
- API: responde correctamente en `/` y `/health`.

### Evidencias de la semana 11

Los registros y resultados de las pruebas se encuentran en:

```text
evidencias/semana11/
```

Incluyen:

- Línea base del Deployment.
- Evidencias del escalado a tres réplicas.
- Monitoreo y eventos.
- Limitación de Metrics API.
- Eliminación controlada y reemplazo de un Pod.
- Pruebas HTTP.
- Restauración final a dos réplicas.

EOF
