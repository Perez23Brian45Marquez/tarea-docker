# Tarea Docker - Redes, Volúmenes y Orquestación de Servicios

## Información del Estudiante

- **Nombre:** Brian Kevin Marquez Perez
- **Carrera:** Ingeniería en Sistemas
- **Materia:** Tecnología Web 1

---

## Descripción del Proyecto

Proyecto que demuestra el uso de Docker mediante la creación y configuración de:
- ✅ Redes personalizadas
- ✅ Volúmenes persistentes
- ✅ Dockerfiles personalizados
- ✅ Orquestación con Docker Compose

---

## Estructura del Proyecto
```
tarea-docker/
├── postgres/
│   └── Dockerfile
├── nginx/
│   ├── Dockerfile
│   └── html/
│       └── index.html
├── compose-dockerfile/
│   └── docker-compose.yml
├── compose-directo/
│   └── docker-compose.yml
└── README.md
```

---

##  Docker Hub

**Usuario de Docker Hub:** `briankmp`

**Imágenes publicadas:**
- [`briankmp/postgres-tarea:latest`](https://hub.docker.com/r/briankmp/postgres-tarea)
- [`briankmp/nginx-tarea:latest`](https://hub.docker.com/r/briankmp/nginx-tarea)

**Descargar imágenes:**
```bash
docker pull briankmp/postgres-tarea:latest
docker pull briankmp/nginx-tarea:latest
```

---

##  Instrucciones de Uso

### Prerrequisitos

**1. Crear la red Docker:**
```bash
docker network create redtarea
```

**2. Crear el volumen Docker:**
```bash
docker volume create volumentarea
```

---

### Opción 1: Ejecutar con Dockerfile (compose-dockerfile)

Este método construye las imágenes desde los Dockerfile personalizados.
```bash
cd compose-dockerfile
docker compose up -d
```

**Acceder a:**
- Página web: http://localhost
- PostgreSQL: `docker exec -it postgres-tarea psql -U admin -d tareavdb`

**Detener:**
```bash
docker compose down
```

---

### Opción 2: Ejecutar con imágenes oficiales (compose-directo)

Este método usa imágenes oficiales de Docker Hub directamente.
```bash
cd compose-directo
docker compose up -d
```

**Acceder a:**
- Página web: http://localhost
- PostgreSQL: `docker exec -it postgres-directo psql -U admin -d tareavdb`

**Detener:**
```bash
docker compose down
```

---

### Opción 3: Usar imágenes desde Docker Hub

Puedes usar las imágenes publicadas en Docker Hub:
```bash
# Descargar imágenes
docker pull briankmp/postgres-tarea:latest
docker pull briankmp/nginx-tarea:latest

# Ejecutar manualmente
docker run -d --name postgres-test --network redtarea \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=admin123 \
  -e POSTGRES_DB=tareavdb \
  -v volumentarea:/var/lib/postgresql \
  briankmp/postgres-tarea:latest

docker run -d --name nginx-test --network redtarea \
  -p 80:80 \
  briankmp/nginx-tarea:latest
```

---

## Componentes Técnicos

### Red Docker
- **Nombre:** `redtarea`
- **Tipo:** bridge
- **Función:** Permite la comunicación entre contenedores

### Volumen Docker
- **Nombre:** `volumentarea`
- **Función:** Persistencia de datos de PostgreSQL

### Base de Datos
- **Imagen:** PostgreSQL 18
- **Puerto:** 5432
- **Usuario:** admin
- **Contraseña:** admin123
- **Base de datos:** tareavdb

### Servidor Web
- **Imagen:** Nginx latest
- **Puerto:** 80
- **Contenido:** Página HTML personalizada

---

##  Comandos de Verificación

### Ver contenedores corriendo
```bash
docker compose ps
```

### Ver logs
```bash
docker compose logs
docker compose logs -f  
```

### Conectarse a PostgreSQL
```bash
docker exec -it postgres-tarea psql -U admin -d tareavdb
```

**Comandos SQL útiles:**
```sql
\l              
\dt             
\d estudiantes  
SELECT * FROM estudiantes;  
\q              
```

### Verificar la red
```bash
docker network inspect redtarea
```

### Verificar el volumen
```bash
docker volume inspect volumentarea
```

---

##  Detener y Limpiar

### Detener servicios
```bash
docker compose down
```

### Detener y eliminar volúmenes
```bash
docker compose down -v
```

### Limpieza completa (CUIDADO: elimina todo)
```bash
docker compose down
docker volume rm volumentarea
docker network rm redtarea
```

---

## 🔗 Enlaces

- **GitHub:** [https://github.com/Perez23Brian45Marquez/tarea-docker](https://github.com/Perez23Brian45Marquez/tarea-docker)
- **Docker Hub:** [https://hub.docker.com/u/briankmp](https://hub.docker.com/u/briankmp)

---

##  Notas Importantes

### Sobre Docker Hub
Docker Hub almacena únicamente **imágenes Docker**, no ejecuta archivos `docker-compose.yml`. 

Los archivos Docker Compose son para:
- Orquestación local en tu máquina
- Despliegue en servidores
- Definición de arquitectura multi-contenedor

**Para compartir el proyecto completo:**
1. Subir las imágenes a Docker Hub 
2. Subir el código fuente a GitHub 
3. Documentar en README cómo usar ambos 

---

## 🎓 Conceptos Demostrados

1.  **Redes Docker:** Comunicación entre contenedores
2.  **Volúmenes:** Persistencia de datos
3. **Dockerfile:** Creación de imágenes personalizadas
4.  **Docker Compose:** Orquestación de servicios
5.  **Docker Hub:** Publicación de imágenes
6.  **GitHub:** Control de versiones del código

---

##  Licencia

Este proyecto es parte de una tarea académica para Tecnología Web 1.

---

**Desarrollado por:** Brian Kevin Marquez Perez  
**Fecha:** Enero 2026