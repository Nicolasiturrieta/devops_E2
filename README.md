# Proyecto Frontend Estatico con Docker y EC2

## Descripcion
Este proyecto deja desplegado un frontend estatico en contenedor Docker, servido con Nginx y ejecutado en AWS EC2. Se excluyen base de datos, backend y servicios dinamicos para enfocarse solo en evidencia de despliegue frontend online.

## Objetivo
Mostrar el frontend online en una instancia EC2 como parte de una evaluacion DevOps de educacion superior, con flujo reproducible de build y publicacion de imagen.

## Tecnologias utilizadas
- React + Vite
- Docker
- Nginx
- Docker Compose
- Docker Hub
- GitHub Actions
- AWS EC2

## Estructura del proyecto
```text
proyecto semestral/
|-- .github/
|   `-- workflows/
|       `-- ci-cd.yml
|-- docs/
|   |-- comandos-ec2.md
|   `-- defensa-tecnica.md
|-- front_despacho/
|   |-- Dockerfile
|   |-- nginx.conf
|   |-- .dockerignore
|   |-- package.json
|   `-- src/...
|-- docker-compose.yml
|-- docker-compose.prod.yml
`-- .env.example
```

## Dockerfile multi-stage
- Etapa de compilacion: usa `node:20-alpine`, instala dependencias y ejecuta `npm run build`.
- Etapa de ejecucion: usa `nginx:alpine`, copia `dist` y sirve en puerto `80`.

## Ejecucion local
Construir imagen local:

```bash
docker build -t frontend-estatico:local ./front_despacho
```

Ejecutar contenedor:

```bash
docker run -d --name frontend-estatico -p 80:80 frontend-estatico:local
```

Ver contenedor:

```bash
docker ps
```

Ver logs:

```bash
docker logs frontend-estatico
```

Detener:

```bash
docker stop frontend-estatico
```

Eliminar:

```bash
docker rm frontend-estatico
```

Alternativa con Docker Compose:

```bash
docker compose up -d --build
```

## Publicacion en Docker Hub
```bash
docker login
docker build -t usuario/frontend-estatico:latest ./front_despacho
docker push usuario/frontend-estatico:latest
```

## Pipeline CI/CD
- Cada `push` a `main` ejecuta GitHub Actions.
- El workflow construye la imagen del frontend.
- La imagen se publica en Docker Hub con tags `latest` y `${github.sha}`.

Secrets requeridos:
- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`

## Despliegue en EC2
Pasos completos en [docs/comandos-ec2.md](docs/comandos-ec2.md). Resumen rapido:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install docker.io -y
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker $USER
# cerrar sesion y volver a entrar
sudo apt install docker-compose-plugin -y
docker --version
docker compose version
mkdir proyecto-frontend
cd proyecto-frontend
```

Crear `docker-compose.prod.yml` en EC2:

```yaml
services:
  frontend:
    image: USUARIO_DOCKERHUB/frontend-estatico:latest
    container_name: frontend-estatico
    restart: always
    ports:
      - "80:80"
```

Levantar:

```bash
docker login # solo si imagen privada
docker compose -f docker-compose.prod.yml up -d
docker ps
docker logs frontend-estatico
```

Prueba web:

```text
http://IP_PUBLICA_EC2
```

## Configuracion Security Group EC2
Reglas recomendadas:
- HTTP: puerto `80`, origen `0.0.0.0/0`.
- SSH: puerto `22`, origen `Mi IP` (o `0.0.0.0/0` solo para pruebas controladas).

No abrir puertos de base de datos, porque esta entrega no usa base de datos.

## Evidencias para la entrega
- Dockerfile multi-stage creado.
- Imagen construida localmente.
- Imagen publicada en Docker Hub.
- Pipeline GitHub Actions ejecutado correctamente.
- Contenedor corriendo en EC2.
- Sitio visible en `http://IP_PUBLICA_EC2`.
- Security Group con puerto 80 abierto.
