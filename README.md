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

## Semana 12 - Observabilidad y revisión defensiva de la imagen

### 1. Observabilidad e incidente

Se analizaron los registros del incidente controlado de la semana 11.

Se documentaron dos observaciones anteriores al incidente:

- 3 de diciembre de 2026, 21:10:24: tres réplicas Running y Ready, sin reinicios.
- 3 de diciembre de 2026, 21:11:00: tres réplicas Running y Ready, sin reinicios.

Después de eliminar intencionalmente un Pod, Kubernetes creó un reemplazo automáticamente. En la última observación registrada, el Deployment tenía nuevamente tres réplicas disponibles.

El 6 de diciembre se verificaron los endpoints HTTP y se confirmó el funcionamiento de la aplicación.

No se atribuyen las pruebas HTTP del 6 de diciembre al instante del incidente del 3 de diciembre.

### 2. Alerta propuesta

Se propuso una alerta de disponibilidad:

- Condición: réplicas disponibles inferiores a las réplicas deseadas.
- Duración: dos minutos consecutivos.
- Nivel: advertencia.
- Acción: notificar al equipo responsable e inspeccionar Deployment, Pods, eventos, registros y endpoint `/health`.
- Recuperación: todas las réplicas disponibles y endpoint `/health` respondiendo correctamente.

La alerta es una propuesta documentada, no una regla implementada en el clúster.

### 3. Escaneo de seguridad con Trivy

Se utilizó Trivy 0.77.0 para analizar la imagen del proyecto.

Imagen inicial:

```
ghcr.io/luz014/panamalogistica:v2.0
```

Se detectaron vulnerabilidades en componentes del sistema Debian y paquetes Python. Entre los componentes Python se identificaron Flask, pip, setuptools, wheel y dependencias relacionadas.

Se actualizaron las dependencias y se construyó una imagen intermedia v2.1. Posteriormente se investigaron las dependencias empaquetadas y las herramientas de instalación que seguían presentes en la imagen.

### 4. Mitigación y nueva imagen

Se creó una imagen multi-stage para reducir los componentes innecesarios del entorno final.

Imagen resultante:

```
ghcr.io/luz014/panamalogistica:v2.2
```

Cambios principales:

- Flask actualizado a 3.1.3.
- Entorno virtual independiente para las dependencias de la aplicación.
- Eliminación de pip, setuptools, wheel y ensurepip del entorno final.
- Configuración de variables para evitar archivos bytecode y mantener los registros de salida.

Resultado del escaneo de v2.2:

- Debian 13.8: 237 vulnerabilidades.
- Debian: 54 HIGH y 0 CRITICAL.
- Paquetes Python: 0 vulnerabilidades detectadas.

Se consultaron las versiones candidatas de paquetes Debian mediante apt-cache policy. Los paquetes revisados no tenían versiones candidatas superiores a las instaladas.

Los hallazgos del sistema operativo quedaron documentados como pendientes de corrección por disponibilidad de actualizaciones del proveedor. Se estableció una revisión para el 13 de diciembre de 2026.

### 5. Prueba funcional en Kubernetes

Para conservar el Deployment original, se creó un Deployment independiente:

```text
panamalogistica-v22
```

Se configuraron dos réplicas con la imagen v2.2 y una prueba de disponibilidad mediante `/health`.

Manifiestos:

```text
k8s/semana12/deployment-v2.2.yaml
k8s/semana12/service-v2.2.yaml
```

Aplicación:

```bash
minikube image load ghcr.io/luz014/panamalogistica:v2.2
kubectl apply -f k8s/semana12/
kubectl rollout status deployment/panamalogistica-v22
```

Comprobación:

```bash
kubectl get deployment panamalogistica-v22
kubectl get pods -l app=panamalogistica-v22
kubectl get service panamalogistica-v22
```

Pruebas HTTP:

```bash
kubectl port-forward service/panamalogistica-v22 8083:80
```

En otra terminal:

```bash
curl http://localhost:8083/
curl http://localhost:8083/health
```

Resultados obtenidos:

- Deployment v2.2: 2/2 réplicas disponibles.
- Pods: 2/2 Running y Ready.
- Endpoint `/`: HTTP 200, versión 2.2.
- Endpoint `/health`: HTTP 200.
- Deployment original: conservado con dos réplicas y la imagen v2.0.

### 6. Evidencias de la semana 12

Los archivos se encuentran en:

```text
evidencias/semana12/
```

Incluyen:

- observabilidad.txt
- alerta-propuesta.txt
- escaneo-inicial.txt
- escaneo-v2.1.txt
- escaneo-v2.2.txt
- escaneo-v2.2.json
- hallazgos-y-mitigacion.txt
- prueba-funcional-v2.2.txt

### 7. Despliegue automatizado con Ansible

**Requisitos:**
- Ansible Core 2.20 o superior.
- Colección kubernetes.core.
- Python Kubernetes.
- Minikube activo y accesible.

**Instalación:**

```bash
ansible-galaxy collection install kubernetes.core
```

Conexión con Kubernetes:

kubectl port-forward service/panamalogistica-v22 8083:80

Ejecutar despliegue (en otra terminal):
ansible-playbook ansible/deploy.yml


Resultado esperado:
- 2 réplicas disponibles.
- HTTP 200 en /health.
- 6 tareas correctas.
- 0 tareas fallidas.

## 8. Instalación y despliegue desde cero en otra computadora

Esta guía permite preparar una computadora nueva y desplegar PanamaLogistica sin depender del entorno de desarrollo original.

### 1. Requisitos

- Git.
- Docker Engine o Docker Desktop.
- Minikube.
- kubectl.
- Python 3 y pip.
- Ansible Core.
- Conexión a Internet.
- Al menos 8 GB de RAM recomendados y virtualización habilitada cuando sea necesaria.

**Guías oficiales de instalación:**

- Git: https://git-scm.com/downloads
- Docker: https://docs.docker.com/get-started/get-docker/
- Minikube: https://minikube.sigs.k8s.io/docs/start/
- kubectl: https://kubernetes.io/docs/tasks/tools/
- Python: https://www.python.org/downloads/
- Ansible: https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html

**Windows:** se recomienda utilizar WSL2 con una distribución Linux, como Ubuntu, y Docker Desktop con integración WSL2. Ansible se ejecuta desde Linux o macOS, no como controlador nativo de Windows.

### 2. Descargar el proyecto

Clonar el repositorio:

```bash
git clone https://github.com/luz014/panamalogistica.git
cd panamalogistica
```

### 3. Preparar Ansible

Crear un entorno virtual de Python:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Instalar Ansible y el cliente de Kubernetes:

```bash
python -m pip install --upgrade pip
python -m pip install ansible-core kubernetes
```

Instalar la colección necesaria:

```bash
ansible-galaxy collection install kubernetes.core
```

### 4. Iniciar Kubernetes

Comprobar que Docker esté funcionando e iniciar Minikube:

```bash
minikube start --driver=docker
```

Verificar el clúster:

```bash
kubectl get nodes
```

### 5. Comprobar el acceso a la imagen

La imagen utilizada por el proyecto está publicada en GitHub Container Registry:

```text
ghcr.io/luz014/panamalogistica:v2.2
```

Comprobar que se puede descargar:

```bash
docker pull ghcr.io/luz014/panamalogistica:v2.2
```

El paquete de GHCR debe ser público para permitir la descarga sin autenticación.

### 6. Ejecutar el despliegue automatizado

En una primera terminal, iniciar el acceso al servicio:

```bash
kubectl port-forward service/panamalogistica-v22 8083:80
```

Mantener el comando ejecutándose.

En una segunda terminal, activar el entorno virtual, entrar al directorio del proyecto y ejecutar:

```bash
ansible-playbook ansible/deploy.yml
```

El playbook aplica los manifiestos de Kubernetes y comprueba que existan dos réplicas disponibles y que la aplicación responda correctamente.

### 7. Verificar el resultado

Consultar el estado de los recursos:

```bash
kubectl get deployments
kubectl get pods
```

Comprobar la respuesta de la aplicación:

```bash
curl http://127.0.0.1:8083/health
```

Respuesta esperada:

```json
{"status":"ok"}
```

### 8. Resultado esperado

- Imagen v2.2 descargada desde GHCR.
- Clúster Minikube funcionando.
- Deployment con dos réplicas disponibles.
- Pods en estado Running y Ready.
- Endpoint `/health` respondiendo correctamente.
- Playbook de Ansible ejecutado sin tareas fallidas.

Con estos pasos, PanamaLogistica puede prepararse y desplegarse en otra computadora compatible sin depender de la máquina donde se desarrolló originalmente.
