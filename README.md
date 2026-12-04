# PanamaLogistica

API REST desarrollada con Flask y desplegada mediante Docker y Kubernetes.

## Requisitos

- Git
- Docker
- kubectl
- Minikube
- Python 3.11 o compatible para ejecutar las pruebas locales

## Imagen publicada

La imagen se publica automáticamente en GitHub Container Registry (GHCR)
mediante GitHub Actions después de superar las pruebas.

- Registry: GitHub Container Registry
- Imagen: ghcr.io/luz014/panamalogistica
- Tag: v2.0
- Commit que activó la publicación: 05b2012
- Digest: sha256:dca1ffa789104668129f8dbbe84b2191c4321c699f8fc9d33dfa39e55a915d01

Para identificar exactamente la imagen desplegada se utiliza su digest,
que permite referenciar una versión inmutable.

## Pruebas locales

Activar el entorno virtual e instalar dependencias:

```bash
source .venv/bin/activate
pip install -r requirements.txt
pytest -v