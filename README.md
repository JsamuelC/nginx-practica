# 🐳 Práctica 6: Ejecutar Servidor Web Nginx con Docker

**Estudiante:** Josue Samuel Campusano
--- 
## 📌 Descripción de la práctica

En esta práctica se creó un servidor web **Nginx** ejecutándose localmente en el computador utilizando **Docker Compose**.

El objetivo fue:

* Crear un entorno web básico
* Montar un volumen con archivos estáticos
* Ejecutar el servidor dentro de un contenedor
* Publicar el proyecto en GitHub
  <img width="1008" height="327" alt="image" src="https://github.com/user-attachments/assets/f2ef67b1-6990-4069-9503-49ddeb26b6c9" />


---

## 📂 Estructura del Proyecto

```
nginx-practica/
│
├── docker-compose.yml
└── src/
    └── index.html
```

---

## 📝 Paso 1: Crear archivo HTML

Se creó un directorio llamado `src` y dentro un archivo `index.html` con el siguiente contenido:

```html
<h1>Hola Mundo</h1>
```

Este archivo es el que Nginx muestra al acceder desde el navegador.

---

## ⚙ Paso 2: Configuración de Docker Compose

Archivo `docker-compose.yml`:

```yaml
version: '3.8'

services:
  nginx:
    image: nginx:latest
    container_name: nginx_local
    ports:
      - "8080:80"
    volumes:
      - ./src:/usr/share/nginx/html
```

### 🔎 Explicación:

* `image: nginx:latest` → Usa la imagen oficial de Nginx.
* `ports: 8080:80` → Expone el servidor en el puerto 8080 del equipo local.
* `volumes` → Conecta la carpeta `src` con el directorio interno de Nginx `/usr/share/nginx/html`.

---

## 🚀 Paso 3: Ejecutar el contenedor

En la terminal, dentro del proyecto:

```bash
docker compose up -d
```

Para verificar que el contenedor está activo:

```bash
docker ps
```

---

## 🌐 Verificación

Se accede desde el navegador a:

```
http://localhost:8080
```

Resultado esperado:

```
Hola Mundo
```

Servidor funcionando correctamente ✅

---

## 🧠 Tecnologías Utilizadas

* Docker
* Docker Compose
* Nginx
* Git
* GitHub

---

## 🎯 Conclusión

Esta práctica permitió:

* Comprender el uso de Docker Compose
* Configurar un servidor Nginx
* Utilizar volúmenes en contenedores
* Publicar un proyecto en GitHub




