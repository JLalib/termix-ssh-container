# 🖥️ Termix - SSH Container Manager

![Termix Logo](https://via.placeholder.com/150x50/0066CC/FFFFFF?text=Termix) <!-- Placeholder for actual logo if available -->

> **Termix** es una plataforma web de gestión de servidores profesional, open source y completamente self-hosted que proporciona acceso SSH, gestión de archivos, túneles y herramientas de infraestructura desde un único panel web. Es la alternativa gratuita y autohospedada ideal para quienes gestionan múltiples servidores sin querer depender de servicios de pago como Termius.

## 📖 Descripción

Termix le permite administrar todos sus servidores remotos desde una sola interfaz web accesible desde cualquier navegador. Elimina la necesidad de clientes SSH tradicionales como PuTTY o Terminal, ofreciendo una solución todo-en-uno para la administración de infraestructura self-hosted.

## 🚀 Características Principales

- ✅ **Acceso total a tus servidores desde cualquier navegador**, sin necesidad de clientes locales
- ✅ **Divide tu terminal en hasta 4 paneles simultáneamente** para trabajo paralelo
- ✅ **Sube, descarga y edita archivos directamente** desde la interfaz web con soporte para sudo
- ✅ **Creación y gestión de túneles** con auto-reconexión y monitoreo de estado
- ✅ **Controla tus contenedores** (start/stop/pause/remove) directamente desde la UI
- ✅ **Soporte automatizado para conexiones a través de hosts intermedios**
- ✅ **Autenticación TOTP (2FA)**, verificación de host keys y soporte para SSH Keys
- ✅ **Acceso remoto optimizado** desde dispositivos iOS y Android

## 📋 Requisitos del Sistema

- [Docker Engine](https://www.docker.com/get-started) (versión 20.10 o superior)
- [Docker Compose](https://docs.docker.com/compose/) (versión 2.0 o superior)
- 1-2 GB de RAM recomendados (para el backend Node.js)
- Espacio en disco: 100 MB mínimo

## 🛠️ Instalación

### Paso 1: Clonar el repositorio

```bash
git clone https://github.com/JLalib/termix-ssh-container.git
cd termix-ssh-container
```

### Paso 2: Crear archivo de variables de entorno

```bash
cp .env.example .env
```

### Paso 3: Editar la configuración

Edite el archivo `.env` con su configuración:
- `TZ`: Su zona horaria (ej: America/Madrid)
- Otras variables según necesite (consultar documentación de Termix)

### Paso 4: Iniciar los contenedores

```bash
docker compose up -d
```

### Paso 5: Verificar el despliegue

```bash
docker compose ps
```

Debería ver el contenedor `termix` en estado `Up`.

### Paso 6: Acceder a la interfaz web

Abra su navegador web y visite:

```
http://localhost:8080
```

## 🔧 Configuración

### Contenido de docker-compose.yml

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

### Volúmenes de persistencia

El siguiente volumen Docker se utiliza para persistir los datos:

- `termix-data:/app/data` - Almacena la base de datos y configuración de Termix

### Puertos expuestos

- `8080:8080` - Interfaz web de Termix

### Variables de entorno

El archivo `.env.example` incluye:
- `TZ=America/Madrid` - Zona horaria (ajustar según su ubicación)

Puede agregar otras variables de entorno según las necesidades de su despliegue de Termix.

## 📖 Uso básico

Una vez que Termix está en funcionamiento:

1. Acceda a `http://localhost:8080` en su navegador
2. Inicie sesión con las credenciales predeterminadas (consulte la documentación de Termix para detalles)
3. Agregue sus servidores remotos proporcionando:
   - Dirección IP o hostname
   - Puerto SSH (por defecto 22)
   - Nombre de usuario
   - Método de autenticación (contraseña o clave SSH)
4. Configure las opciones según sus necesidades (terminal, gestor de archivos, túneles, etc.)
5. ¡Comience a administrar sus servidores desde el navegador!

## 📋 Mantenimiento

### Ver los logs

```bash
docker compose logs -f termix
```

### Reiniciar el servicio

```bash
docker compose restart
```

### Actualizar Termix

```bash
docker compose pull
docker compose up -d
```

### Copia de seguridad de la configuración

Simplemente copie el volumen de datos:

```bash
# Si está usando un volumen nombrado como en el docker-compose.yml:
docker run --rm -v termix-ssh-container_termix-data:/data -v $(pwd)/backup:/backup alpine tar czf /backup/termix-data-$(date +%Y%m%d).tar.gz -C /data .
```

### Restaurar la configuración

```bash
# Para volumen nombrado:
docker run --rm -v termix-ssh-container_termix-data:/data -v $(pwd)/backup:/backup alpine tar xzf /backup/termix-data-YYYYMMDD.tar.gz -C /data
```

## 🛡️ Seguridad

- Este contenedor está diseñado para uso en redes de confianza. Si planea exponerlo a internet, tome las precauciones necesarias.
- **Prácticas recomendadas:**
  - No exponga directamente el puerto 8080 a internet sin protección
  - Considere usar un proxy inverso como Nginx o Traefik con SSL/TLS
  - Implemente autenticación fuerte en su nivel de red si es necesario
  - Mantenga actualizada la imagen de Termix
  - Revise los periódicos periódicamente para detectar actividades inusuales

## 📚 Recursos adicionales

- [Repositorio oficial de Termix](https://github.com/termix/termix) (proyecto principal)
- [Tutorial de GenByte que inspiró este proyecto](https://genbyte.blogspot.com/2025/10/termix-la-solucion-definitiva-para-la.html)
- [Documentación de Docker sobre Compose](https://docs.docker.com/compose/)
- [Guía de seguridad para contenedores Docker](https://docs.docker.com/engine/security/)

## 🙏 Créditos

- Este `docker-compose.yml` y `README.md` fueron generados a partir del tutorial del blog de Genbyte: [Termix: La Solución Definitiva para la Administración de Servidores desde el Navegador](https://genbyte.blogspot.com/2025/10/termix-la-solucion-definitiva-para-la.html)
- Desarrollado por la comunidad de Termix
- Inspirado en la necesidad de una solución web gratuita y autohospedada para administración de servidores SSH

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

---

🚀 ¡Disfrute de una administración de servidores simplificada y segura con Termix!