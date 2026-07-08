# Termix SSH Container

Contenedor Docker para Termix: solución definitiva para administración de servidores SSH desde el navegador.

## ¿Qué es Termix?

Termix es una plataforma web de gestión de servidores profesional, open source y completamente self-hosted que proporciona acceso SSH, gestión de archivos, túneles y herramientas de infraestructura desde un único panel web. Es la alternativa gratuita y autohospedada ideal para quienes gestionan múltiples servidores sin querer depender de servicios de pago como Termius.

## Características Principales

- ✅ **Acceso total a tus servidores desde cualquier navegador**, sin necesidad de clientes locales
- ✅ **Divide tu terminal en hasta 4 paneles simultáneamente** para trabajo paralelo
- ✅ **Sube, descarga y edita archivos directamente** desde la interfaz web con soporte para sudo
- ✅ **Creación y gestión de túneles** con auto-reconexión y monitoreo de estado
- ✅ **Controla tus contenedores** (start/stop/pause/remove) directamente desde la UI
- ✅ **Soporte automatizado para conexiones a través de hosts intermedios**
- ✅ **Autenticación TOTP (2FA)**, verificación de host keys y soporte para SSH Keys
- ✅ **Acceso remoto optimizado** desde dispositivos iOS y Android

## Requisitos del Sistema

- 1-2 GB de RAM (para el backend Node.js)
- Docker y Docker Compose instalados

## Cómo usar este repositorio

1. Clona este repositorio:
   ```
   bash
   git clone https://github.com/JLalib/termix-ssh-container.git
   cd termix-ssh-container
   ```

2. Copia el archivo de ejemplo de variables de entorno:
   ```
   bash
   cp .env.example .env
   ```

3. Edita el archivo `.env` con tu configuración:
   - `TZ`: Tu zona horaria (ej: America/Madrid)
   - Otras variables según necesites (consultar documentación de Termix)

4. Levanta el contenedor:
   ```
   bash
   docker-compose up -d
   ```

5. Accede a la interfaz web en: `http://localhost:8080` (o el puerto que configuraras)

## Contenido de docker-compose.yml

```yaml
version: '3.8'

services:
  termix:
    image: ghcr.io/lukegus/termix:latest
    container_name: termix
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - termix-data:/app/data
    environment:
      - PORT=8080

volumes:
  termix-data:
```

## Configuración

El archivo `docker-compose.yml` está configurado para usar la imagen oficial de Termix. Puedes personalizar:
- Puertos (modificando el mapeo de puertos en docker-compose.yml)
- Variables de entorno (en el archivo .env)
- Volúmenes (para persistir datos)

## Notas importantes

- Este contenedor está basado en el tutorial de GenByte: [Termix: La Solución Definitiva para la Administración de Servidores desde el Navegador](https://genbyte.blogspot.com/2025/10/termix-la-solucion-definitiva-para-la.html)
- Asegúrate de proteger tu instancia de Termix, especialmente si la expones a internet
- Considera usar un proxy inverso como Nginx o Traefik con SSL para acceso seguro

## Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para detalles.

---

*Hecho con ❤️ para la comunidad de sysadmins y devops*