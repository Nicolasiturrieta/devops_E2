# Guion de defensa tecnica (10 minutos)

## 1. Objetivo del despliegue
El objetivo fue desplegar un frontend estatico en internet como evidencia practica de un proceso DevOps. El alcance se limito a frontend, sin base de datos ni backend, para mantener una entrega simple, funcional y defendible.

## 2. Por que se uso Docker
Docker permite empaquetar la aplicacion con sus dependencias en una imagen inmutable. Eso asegura que el frontend se ejecute igual en desarrollo, en CI y en EC2, reduciendo errores por diferencias de entorno.

## 3. Como funciona el Dockerfile multi-stage
El Dockerfile se dividio en dos etapas:
- Compilacion con Node: instala dependencias y ejecuta `npm run build`.
- Ejecucion con Nginx: copia solo los archivos estaticos de `dist`.

Este enfoque reduce el tamano final de la imagen y mejora seguridad porque no expone herramientas de build en produccion.

## 4. Por que se usa Nginx
Nginx es ligero y muy estable para servir contenido estatico. Ademas, se configuro `try_files` para soportar rutas SPA, evitando errores 404 al recargar paginas internas.

## 5. Como se publica la imagen en Docker Hub
La imagen se construye con el Dockerfile del frontend y se publica en Docker Hub con dos tags:
- `latest` para despliegue directo.
- `sha` para trazabilidad de versiones.

Esto permite identificar exactamente que commit genero cada imagen.

## 6. Como GitHub Actions automatiza build y push
Con cada push a `main`, el workflow:
- Descarga el codigo.
- Configura Buildx.
- Hace login en Docker Hub con secretos.
- Construye y publica la imagen.

Asi se elimina trabajo manual y se estandariza el pipeline CI/CD basico.

## 7. Como EC2 ejecuta la imagen con Docker
En la instancia Ubuntu se instala Docker y Docker Compose plugin. Luego se usa un `docker-compose.prod.yml` que referencia la imagen publicada en Docker Hub y expone el puerto 80 para acceso web.

## 8. Evidencia de funcionamiento
Las evidencias de cumplimiento son:
- Dockerfile multi-stage implementado.
- Pipeline exitoso en GitHub Actions.
- Imagen visible en Docker Hub.
- Contenedor activo en EC2 (`docker ps`).
- Sitio accesible desde navegador en `http://IP_PUBLICA_EC2`.
- Security Group con HTTP 80 habilitado.

## 9. Conclusion DevOps
La solucion cumple una practica DevOps realista y acotada: empaquetado reproducible, automatizacion de build/push y despliegue en nube con evidencia verificable. Se priorizo simplicidad operacional y claridad tecnica para contexto academico.
