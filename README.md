# 🐳 Laboratorio 1 — Docker Swarm: TechRetail

**Curso:** Desarrollo de Soluciones en la Nube  
**Estudiante:** Enrique Valois Oporto Rojas  
**Docente:** Jaime Farfán  
**Instituto:** Tecsup  

---

## 📋 Descripción

Implementación de un clúster **Docker Swarm** para orquestar los microservicios de TechRetail, una empresa peruana de e-commerce. El sistema distribuye 5 servicios en 3 nodos (1 manager + 2 workers) con balanceo de carga automático y escalado dinámico.

---

## 🏗️ Arquitectura

```
┌─────────────────────────────────────────────────────┐
│              DOCKER SWARM CLUSTER                   │
│                                                     │
│  ┌───────────┐   ┌───────────┐   ┌───────────┐      │
│  │  Manager  │   │ Worker 1  │   │ Worker 2  │      │
│  │  (Leader) │   │           │   │           │      │
│  └─────┬─────┘   └─────┬─────┘   └─────┬─────┘      │
│        │               │               │            │
│  ┌─────▼───────────────▼───────────────▼──────┐     │
│  │       Red Overlay (techretail_net)         │     │
│  └──────┬──────────┬──────────┬──────────┬────┘     │
│         │          │          │          │          │
│   [frontend]  [backend]  [database]  [redis]        │
│   5 réplicas  2 réplicas  1 réplica   1 réplica     │
└─────────────────────────────────────────────────────┘
```

---

## 🛠️ Servicios

| Servicio | Imagen | Réplicas | Puerto |
|----------|--------|----------|--------|
| frontend | nginx:alpine | 5 | 80:80 |
| backend | node:18-alpine | 2 | — |
| database | mysql:8 | 1 | — |
| cache | redis:7-alpine | 1 | — |
| visualizer | nginx:alpine | 1 | 8080:80 |

---

## 🚀 Instrucciones de Despliegue

### Prerrequisitos
- Docker Desktop instalado
- macOS / Linux / Windows con WSL2

### 1. Crear los nodos DinD

```bash
docker run -d --privileged --name manager \
  --hostname manager \
  -p 8080:8080 -p 80:80 \
  docker:dind

docker run -d --privileged --name worker1 \
  --hostname worker1 \
  docker:dind

docker run -d --privileged --name worker2 \
  --hostname worker2 \
  docker:dind
```

### 2. Obtener IP del manager

```bash
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' manager
```

### 3. Inicializar el Swarm

```bash
docker exec -it manager docker swarm init --advertise-addr <IP_MANAGER>
```

### 4. Unir los workers

```bash
docker exec -it worker1 docker swarm join --token <TOKEN> <IP_MANAGER>:2377
docker exec -it worker2 docker swarm join --token <TOKEN> <IP_MANAGER>:2377
```

### 5. Verificar el clúster

```bash
docker exec -it manager docker node ls
```

### 6. Crear el secret

```bash
docker exec -it manager sh -c "echo 'MiPasswordSegura123' | docker secret create db_password -"
```

### 7. Copiar y desplegar el stack

```bash
docker cp docker-compose.yml manager:/docker-compose.yml
docker exec -it manager docker stack deploy -c /docker-compose.yml techretail
```

### 8. Verificar servicios

```bash
docker exec -it manager docker stack services techretail
docker exec -it manager docker service ps techretail_frontend
```

### 9. Escalar dinámicamente

```bash
docker exec -it manager docker service scale techretail_frontend=5
```

---

## 🌐 Acceso

| Servicio | URL |
|----------|-----|
| Frontend | http://localhost:80 |
| Visualizador | http://localhost:8080 |

---

## 🧹 Limpiar el entorno

```bash
docker exec -it manager docker stack rm techretail
docker stop manager worker1 worker2
docker rm manager worker1 worker2
```

---

## ⚠️ Notas

- **Apple Silicon (ARM64):** La imagen `dockersamples/visualizer` no es compatible con ARM64. Se reemplazó por `nginx:alpine`.
- **Play with Docker** fue descontinuado en marzo 2026. Se usó Docker-in-Docker (DinD) como alternativa local.

---

## 📁 Estructura del repositorio

```
.
├── docker-compose.yml   # Stack completo de Docker Swarm
└── README.md            # Este archivo
```
