# MINIWEBAPP - Parcial Final Servicios Telematicos

Aplicación web con Flask, MySQL y Nginx containerizada con Docker, lista para despliegue en AWS EC2.

## Tecnologías

- **Python 3.9** + Flask 3.1.0
- **MySQL 8.0**
- **Nginx** (Reverse Proxy)
- **Docker & Docker Compose**
- **Gunicorn** (Servidor WSGI)


## Ejecución Local

```bash
# Clonar repositorio
git clone https://github.com/tu-usuario/MINIWEBAPP.git
cd MINIWEBAPP
# Inicial Maquina virtual con vagrant
vagrant up
# Iniciar servicios
docker-compose up -d

```

## Despliegue en AWS EC2

### 1. Crear instancia EC2
- **AMI**: Ubuntu Server 22.04 LTS
- **Tipo**: t2.micro
- **Security Group**: Abrir puertos 22 (SSH), 80 (HTTP), 443 (HTTPS)

### 2. Conectar por SSH
```bash
chmod 400 tu-clave.pem
ssh -i tu-clave.pem ubuntu@TU-IP-PUBLICA
```

### 3. Instalar Docker
```bash
# Actualizar sistema
sudo apt update && sudo apt upgrade -y

# Instalar Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker ubuntu
newgrp docker

# Instalar Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

### 4. Transferir proyecto
```bash
# Opción 1: Con SCP (desde tu máquina local)
scp -i tu-clave.pem -r MINIWEBAPP ubuntu@TU-IP-PUBLICA:~/

# Opción 2: Con Git (en EC2)
git clone https://github.com/tu-usuario/MINIWEBAPP.git
```

### 5. Ejecutar aplicación
```bash
cd MINIWEBAPP
docker-compose up --build -d
```


## API Endpoints

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/users` | Obtener todos los usuarios |
| POST | `/api/users` | Crear nuevo usuario |
| PUT | `/api/users/<id>` | Actualizar usuario |
| DELETE | `/api/users/<id>` | Eliminar usuario |


## Puertos

- **80**: HTTP (Nginx)
- **443**: HTTPS (Nginx)
- **3306**: MySQL
- **5000**: Flask (interno)

## Urls Importantes
- Aplicación: https://192.168.50.3
- Prometheus: http://192.168.50.3:9090
- Grafana: http://192.168.50.3:3000
- Métricas aplicación: http://192.68.50.3/metrics
- Métricas de hardware(Node exporter): http://192.168.50.3:9100
- Metricas de base de datos: http://192.168.50.3:9104