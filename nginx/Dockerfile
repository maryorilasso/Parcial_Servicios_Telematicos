FROM nginx:alpine

# Instalar OpenSSL
RUN apk add --no-cache openssl

# Crear directorio para certificados
RUN mkdir -p /etc/nginx/certs

# Generar certificado SSL autofirmado
RUN openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /etc/nginx/certs/nginx.key \
    -out /etc/nginx/certs/nginx.crt \
    -subj "/C=CO/ST=Valle/L=Cali/O=CloudNova/CN=192.168.50.3"

# Establecer permisos
RUN chmod 644 /etc/nginx/certs/nginx.crt && \
    chmod 600 /etc/nginx/certs/nginx.key

# Copiar configuración de nginx
COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 80 443

CMD ["nginx", "-g", "daemon off;"]
