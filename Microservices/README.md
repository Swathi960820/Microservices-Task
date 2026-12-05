# Microservices Containerization with Docker Compose

Containerized setup for four Node.js microservices with Docker Compose:
- **User Service:** `http://localhost:3000`
- **Product Service:** `http://localhost:3001`
- **Order Service:** `http://localhost:3002`
- **Gateway Service:** `http://localhost:3003`

## Prerequisites
- Docker Desktop or Docker Engine (with Docker Compose)
- Git (optional, for cloning the repository)

## Setup Instructions
1. Clone the project repository and open a terminal in the root directory.
2. Build the images and start all services on the shared network using the below command
   ```bash
   docker compose up --build -d

## Troubleshooting
Commands to troubleshoot the containers.
1. List all containers:
    ```bash
    docker ps -a

2. View logs:
    ```bash
    docker logs <container>

3. Follow logs realtime:
    ```bash
    docker logs -f <container>

4. Open interactive shell inside the container:
    ```bash
    docker exec -it <container> sh

5. List docker networks:
    ```bash
    docker network ls

6. List volumes:
    ```bash
    docker volume ls

7. Stop the existing containers:
    ```bash
    docker compose stop

8. Restart the stopped containers:
    ```bash
    docker compose start

9. Stop and remove the running containers:
    ```bash
    docker compose down

10. Stop and remove the running containers and volumes:
    ```bash
    docker compose down -v

11. Check the existing images:
    ```bash
    docker images

## Screenshots
1. Running containers ![Running containers](image.png)
2. User service, get users call ![user-service](image-1.png)
3. Product service, get products call ![products-service](image-2.png)
4. Order service, get orders call ![order-service](image-3.png)
5. Gateway service, get users, products and orders calls ![gateway-service](image-4.png)