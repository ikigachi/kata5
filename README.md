# Kata 5 · Videogames

![Java 25](https://img.shields.io/badge/Java-25-orange?style=flat-square)
![Maven 3.9.16](https://img.shields.io/badge/Maven-3.9.16-C71A36?style=flat-square)

This branch serves a videogame catalog through two NGINX routes. Each route uses its own pair of Java replicas registered with Consul. The client prints the responding replica from the `X-Node` header.

## Build and run

Use JDK 25 or later and Apache Maven 3.9.16. Start Docker Desktop with Compose and run these commands from the repository root in Bash or Git Bash. Check the Maven and Java versions in the first command's output.

```bash
mvn --version
mvn -f videogame-service/pom.xml package
mvn -f videogame-client/pom.xml package
cd load-balancer
bash start.sh
```

Leave this terminal open. From the repository root in a second terminal, start the client.

```bash
java -jar videogame-client/target/videogame-client-1.0.jar
```

## Check the replicas

After Consul's health checks and DNS updates, look for both nodes on each route.

| Route on `http://localhost:8080` | Consul service | Expected nodes |
| --- | --- | --- |
| `/api/v1/videogames/` | `videogame_service_v1` | `videogame-v1-a`, `videogame-v1-b` |
| `/api/v2/videogames/` | `videogame_service_v2` | `videogame-v2-a`, `videogame-v2-b` |

The [startup script](load-balancer/start.sh) uses host ports 8081–8084. The [Compose file](load-balancer/compose.yaml) exposes NGINX on port 8080 and Consul on 8500. Run one branch at a time because they share these ports.

Stop the client and the four Java replicas before running `docker compose -f load-balancer/compose.yaml down` from the repository root.

[Deployment guide and demo for the movie version](https://github.com/ikigachi/kata5/tree/master#verification-and-tests)
