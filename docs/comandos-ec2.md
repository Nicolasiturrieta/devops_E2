# Comandos EC2 para levantar el frontend estatico

## 1) Actualizar servidor
```bash
sudo apt update && sudo apt upgrade -y
```

## 2) Instalar Docker
```bash
sudo apt install docker.io -y
```

## 3) Habilitar Docker
```bash
sudo systemctl enable docker
sudo systemctl start docker
```

## 4) Agregar usuario al grupo Docker
```bash
sudo usermod -aG docker $USER
```

Despues de este comando debes cerrar sesion SSH y volver a entrar para aplicar permisos.

## 5) Instalar Docker Compose plugin
```bash
sudo apt install docker-compose-plugin -y
```

## 6) Verificar versiones
```bash
docker --version
docker compose version
```

## 7) Crear carpeta de despliegue
```bash
mkdir proyecto-frontend
cd proyecto-frontend
```

## 8) Crear archivo docker-compose.prod.yml en EC2
```yaml
services:
  frontend:
    image: USUARIO_DOCKERHUB/frontend-estatico:latest
    container_name: frontend-estatico
    restart: always
    ports:
      - "80:80"
```

## 9) Iniciar sesion en Docker Hub (solo si imagen privada)
```bash
docker login
```

## 10) Levantar contenedor
```bash
docker compose -f docker-compose.prod.yml up -d
```

## 11) Verificar estado y logs
```bash
docker ps
docker logs frontend-estatico
```

## 12) Probar en navegador
```text
http://IP_PUBLICA_EC2
```

## Security Group EC2 requerido
- HTTP, puerto 80, origen `0.0.0.0/0`.
- SSH, puerto 22, origen `Mi IP` (o `0.0.0.0/0` solo en pruebas).

No abrir puertos de base de datos.
