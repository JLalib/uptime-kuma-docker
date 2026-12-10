# 📊 Uptime Kuma - Monitor de Tiempo de Actividad Autohospedado

[![GitHub Stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=for-the-badge&logo=github)](https://github.com/louislam/uptime-kuma)
[![Docker Pulls](https://img.shields.io/docker/pulls/louislam/uptime-kuma?style=for-the-badge&logo=docker)](https://hub.docker.com/r/louislam/uptime-kuma)
[![License](https://img.shields.io/github/license/louislam/uptime-kuma?style=for-the-badge)](https://github.com/louislam/uptime-kuma/blob/master/LICENSE)
[![GitHub Release](https://img.shields.io/github/v/release/louislam/uptime-kuma?style=for-the-badge)](https://github.com/louislam/uptime-kuma/releases)

## 📋 Descripción general

**Uptime Kuma** es una herramienta de monitoreo de tiempo de actividad (*uptime*) autohospedada, diseñada como alternativa open source a servicios como Uptime Robot. Desarrollada por **Louis Lam**, ofrece una interfaz de usuario reactiva construida con **Vue 3** y **Vite**, comunicación en tiempo real mediante **Socket.io** y almacenamiento basado en **SQLite**.

El proyecto cuenta con **más de 92.000 estrellas en GitHub** y se distribuye bajo licencia **MIT**. Permite monitorizar múltiples tipos de endpoints —HTTP(S), TCP, palabras clave en respuestas HTTP, consultas JSON, WebSocket, Ping, registros DNS, servidores de juegos Steam y contenedores Docker— con intervalos de verificación de **20 segundos**.

Incluye sistema de notificaciones con **más de 90 proveedores** (Telegram, Discord, Slack, Email SMTP, Gotify, Pushover, entre otros), páginas de estado públicas personalizables, gráficos de latencia, información de certificados TLS, soporte para proxy inverso y autenticación de dos factores (2FA).

> 🎥 **Vídeo tutorial**: [Mira la instalación completa en YouTube](https://www.youtube.com/@GENBYTE) (canal GENBYTE)

## ✨ Características principales

- **Monitorización multiprotocolo**: HTTP(S), TCP, HTTP(S) Keyword, HTTP(S) Json Query, WebSocket, Ping, DNS Record, Push, Steam Game Server y contenedores Docker
- **Interfaz reactiva y rápida**: UI/UX con Vue 3, Vite y Bootstrap 5, actualizaciones en tiempo real vía Socket.io sin recargar página
- **Notificaciones extensivas**: +90 servicios integrados (Telegram, Discord, Gotify, Slack, Pushover, Email SMTP, webhooks genéricos)
- **Páginas de estado públicas**: Múltiples páginas mapeables a dominios personalizados para visibilidad externa
- **Gráficos de latencia y certificados**: Histórico de ping con gráficos y detalle de certificados TLS (validez, emisor, algoritmo)
- **Soporte multiidioma y 2FA**: Interfaz traducida vía Weblate y autenticación de dos factores para acceso administrativo
- **Compatibilidad con proxy inverso**: Funcionamiento detrás de Nginx, Traefik, Caddy con cabeceras X-Forwarded-For y X-Real-IP
- **Despliegue sencillo con Docker**: Imagen oficial multi-arquitectura (amd64/arm64) en Docker Hub, persistencia en volumen, reinicio automático

## 📋 Requisitos del sistema

- **Docker Engine** y **Docker Compose** (recomendado)
- **Node.js = 26.2.0** para instalación sin Docker
- **Git** para clonar el repositorio
- **PM2** para gestión de procesos en instalación sin Docker
- Sistema de archivos local (**NFS no soportado** para persistencia)
- **Puerto 3001** disponible en el host
- **Linux** (Debian, Ubuntu, Fedora, Arch), **Windows 10/Server 2012 R2** o superior

## 🐳 Instalación

### Despliegue con Docker Compose (recomendado)

```bash
mkdir uptime-kuma
cd uptime-kuma
curl -o compose.yaml https://raw.githubusercontent.com/louislam/uptime-kuma/master/compose.yaml
docker compose up -d
```

### Despliegue con Docker CLI

```bash
docker run -d \
  --restart=unless-stopped \
  -p 3001:3001 \
  -v uptime-kuma:/app/data \
  --name uptime-kuma \
  louislam/uptime-kuma:2
```

### Instalación sin Docker (Node.js + PM2)

```bash
git clone https://github.com/louislam/uptime-kuma.git
cd uptime-kuma
npm run setup
npm install pm2 -g
pm2 install pm2-logrotate
pm2 start server/server.js --name uptime-kuma
pm2 startup
pm2 save
```

### Acceso a la interfaz web

- **Local**: `http://localhost:3001`
- **Red**: `http://<IP-del-servidor>:3001`

> En el primer acceso se solicita crear **usuario administrador y contraseña**.

### Exposición solo en localhost

```yaml
# En docker-compose.yml o docker run
ports:
  - "127.0.0.1:3001:3001"
```

## ⚙️ Configuración

1. **Proxy inverso (Nginx/Traefik/Caddy)**: Configurar cabeceras para WebSocket y IP real del cliente
2. **Certificados TLS**: Usar Let's Encrypt o certificados propios para HTTPS
3. **Cabeceras obligatorias**:
   - `X-Real-IP`
   - `X-Forwarded-For`
   - `X-Forwarded-Proto`
   - `Upgrade` / `Connection` para WebSocket
4. **Puerto interno**: Fijo en **3001** (no configurable vía variable de entorno)
5. **Persistencia**: Volumen mapeado a `/app/data` (SQLite + configuración)
6. **Autenticación 2FA**: Activable desde la interfaz web tras primer inicio
7. **Idioma**: Seleccionable en ajustes (traducciones gestionadas en Weblate)
8. **Notificaciones**: Configurar proveedores en la UI (90+ disponibles)
9. **Páginas de estado**: Crear y mapear a dominios personalizados desde la UI
10. **Intervalos de verificación**: Mínimo 20 segundos por monitor

## 🚀 Primeros pasos

1. **Desplegar** con Docker Compose (ver sección Instalación)
2. **Acceder** a `http://localhost:3001` o `http://<IP>:3001`
3. **Crear** usuario administrador y contraseña segura
4. **Activar 2FA** en Perfil → Autenticación de dos factores
5. **Añadir primer monitor**: Tipo HTTP(S), URL objetivo, intervalo 60s
6. **Configurar notificación**: Telegram/Discord/Email en Ajustes → Notificaciones
7. **Crear página de estado** (opcional): Ajustes → Página de estado → Nueva
8. **Probar caída**: Detener servicio monitorizado y verificar alerta
9. **Revisar gráficos**: Panel principal → Monitor → Gráfico de latencia
10. **Backup inicial**: `docker compose stop && tar -czf backup-$(date +%F).tar.gz data && docker compose start`

## 💡 Casos de uso

- Monitorización de disponibilidad de **sitios web, APIs y microservicios** HTTP/HTTPS
- Supervisión de **puertos TCP** de bases de datos, colas de mensajes y servicios internos
- Verificación de **contenido específico** en respuestas HTTP (palabras clave, JSON)
- Comprobación de **conectividad WebSocket** en aplicaciones de tiempo real
- Monitorización de **latencia ICMP (Ping)** y **resolución de registros DNS**
- Control de **estado de contenedores Docker** en el mismo host o remotos
- **Alertas de expiración de certificados TLS** y cambios en cadena de confianza
- **Páginas de estado públicas** para comunicar incidencias a clientes o equipos
- Notificación de **caídas y recuperaciones** vía Telegram, Discord, Slack, Email u otros 90+ canales
- **Auditoría de tiempo de actividad histórico** con gráficos de latencia por endpoint

## 🔒 Acceso remoto seguro

### Ejemplo Nginx con TLS y WebSocket

```nginx
server {
    listen 80;
    server_name monitor.tudominio.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name monitor.tudominio.com;

    ssl_certificate /etc/letsencrypt/live/monitor.tudominio.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/monitor.tudominio.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache off;
        proxy_read_timeout 90s;
    }
}
```

> **Alternativas**: Traefik (labels Docker), Caddy (configuración automática HTTPS), Cloudflare Tunnel.

## 🛠️ Gestión y mantenimiento

### Copia de seguridad de datos

```bash
# Backup con Docker Compose
cd uptime-kuma
docker compose stop
tar -czf uptime-kuma-backup-$(date +%F).tar.gz data
docker compose start
```

### Restablecimiento de contraseña y 2FA

```bash
# Dentro del contenedor o host con Node.js
npm run reset-password
npm run remove-2fa
```

### Limpieza de logs y optimización

```bash
# Ver logs recientes
docker logs --tail 100 -f uptime-kuma

# Limitar logs en nuevo contenedor
docker run -d --restart=unless-stopped \
  --log-opt max-size=10m --log-opt max-file=3 \
  -p 3001:3001 -v uptime-kuma:/app/data \
  --name uptime-kuma louislam/uptime-kuma:2
```

> En modo non-Docker, **PM2 + pm2-logrotate** gestiona la rotación automática.

### Actualización de versión

```bash
cd uptime-kuma
docker compose pull
docker compose down
docker compose up -d
```

## 📝 Licencia

**MIT License** — Copyright (c) 2024 Louis Lam

Ver [LICENSE](https://github.com/louislam/uptime-kuma/blob/master/LICENSE) en el repositorio oficial.

---

> 📖 **Artículo original**: [Uptime Kuma: Herramienta de monitoreo autohospedada con interfaz reactiva](https://genbyte.blogspot.com/2026/11/uptime-kuma-herramienta-de-monitoreo.html)  
> 🎬 **Canal YouTube**: [GENBYTE](https://www.youtube.com/@GENBYTE)  
> 💬 **Comunidad**: [Reddit r/UptimeKuma](https://www.reddit.com/r/UptimeKuma/) | [Discord](https://discord.gg/uptime-kuma) | [GitHub Issues](https://github.com/louislam/uptime-kuma/issues)