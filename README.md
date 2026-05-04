# ⚡ Proyecto: Infraestructura TechRetail con Docker Swarm

**Curso:** Desarrollo de Soluciones en la Nube  
**Estudiante:** Enrique Valois Oporto Rojas  
**Docente:** Jaime Farfán  
**Instituto:** Tecsup  

---

## 📖 1. Contexto del Caso
**TechRetail** es una empresa peruana de e-commerce que enfrentaba caídas críticas durante campañas como el "Cyber Days". Con pérdidas estimadas en S/. 15,000 por hora de inactividad, se ha migrado su infraestructura a microservicios para garantizar:
* **Escalabilidad Horizontal:** Capacidad de responder ante picos de demanda.
* **Alta Disponibilidad:** Reinicio automático de servicios ante fallos.
* **Balanceo de Carga:** Distribución inteligente del tráfico entre réplicas.

---

## 🏗️ 2. Arquitectura del Clúster
El sistema se despliega sobre una red de tipo **Overlay** denominada `techretail_net` para permitir la comunicación segura entre nodos.
```text
┌─────────────────────────────────────────────────────┐
│             CORE DOCKER SWARM CLUSTER               │
│                                                     │
│  ┌───────────┐     ┌───────────┐     ┌───────────┐  │
│  │  Manager  │     │  Worker 1 │     │  Worker 2 │  │
│  │ (Orquest) │     │  (Tasks)  │     │  (Tasks)  │  │
│  └─────┬─────┘     └─────┬─────┘     └─────┬─────┘  │
│        │                 │                 │        │
│  ┌─────▼─────────────────▼─────────────────▼─────┐  │
│  │         VIRTUAL OVERLAY NETWORK               │  │
│  └──────┬──────────┬──────────┬──────────┬───────┘  │
│         │          │          │          │          │
│   [frontend]  [backend]  [database]  [redis]        │
│   5 réplicas  2 réplicas  1 réplica   1 réplica     │
└─────────────────────────────────────────────────────┘
```

---

## 🛠️ 3. Especificación de Servicios

| Microservicio | Imagen Sugerida | Réplicas | Propósito |
| :--- | :--- | :---: | :--- |
| **Frontend** | `nginx:alpine` | 5 | Tienda en línea |
| **Backend** | `node:18-alpine` | 2 | API REST y lógica de negocio |
| **Database** | `mysql:8` | 1 | Persistencia de datos |
| **Cache** | `redis:7-alpine` | 1 | Rendimiento de consultas |
| **Visualizer** | `nginx:alpine`* | 1 | Monitoreo del estado del clúster |

> **Nota:** Se utiliza `nginx:alpine` para el visualizador por compatibilidad con arquitecturas modernas.

---

## 🚀 4. Guía de Ejecución

### A. Preparación de Infraestructura (DinD)
Simulamos el entorno de red utilizando Docker-in-Docker para evitar conflictos de puertos locales.
```bash
docker run -d --privileged --name manager --hostname manager -p 8080:8080 -p 80:80 docker:dind
docker run -d --privileged --name worker1 --hostname worker1 docker:dind
docker run -d --privileged --name worker2 --hostname worker2 docker:dind
```

### B. Inicialización del Swarm
```bash
# Obtener IP interna del nodo maestro
IP_MGR=$(docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' manager)

# Activar modo Swarm
docker exec -it manager docker swarm init --advertise-addr $IP_MGR

# Obtener token de unión para Workers
docker exec -it manager docker swarm join-token worker
```

### C. Unión de Nodos y Seguridad
```bash
# Unir Workers (Reemplaza TU_TOKEN con el resultado anterior)
docker exec -it worker1 docker swarm join --token TU_TOKEN $IP_MGR:2377
docker exec -it worker2 docker swarm join --token TU_TOKEN $IP_MGR:2377

# Gestión de credenciales sensibles (Secrets)
docker exec -it manager sh -c "echo 'AdminPass2026' | docker secret create db_password -"
```

### D. Despliegue del Stack
```bash
# Transferir configuración y lanzar servicios
docker cp docker-compose.yml manager:/docker-compose.yml
docker exec -it manager docker stack deploy -c /docker-compose.yml techretail
```

---

## 📈 5. Verificación y Escalado Dinámico

Para comprobar el estado de salud y escalar el frontend según la demanda:
```bash
# Ver servicios activos
docker exec -it manager docker stack services techretail

# Escalado en caliente a 10 réplicas
docker exec -it manager docker service scale techretail_frontend=10
```

---

## 🔗 6. Puntos de Acceso
* **🛒 E-commerce:** [http://localhost:80](http://localhost:80)
* **📊 Monitor:** [http://localhost:8080](http://localhost:8080)

---

## 🧹 7. Limpieza
```bash
docker exec -it manager docker stack rm techretail
docker stop manager worker1 worker2 && docker rm manager worker1 worker2
```

---

## 📁 Estructura del Proyecto
```text
.
├── docker-compose.yml   # Definición del Stack (Redes, Volúmenes, Secretos)
└── README.md            # Documentación técnica completa
```
