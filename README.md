<h1 align="center">Kata 5 · Dynamic Load Balancing</h1>

<p align="center"><strong>A Java movie service behind NGINX and Consul</strong><br>
Query two routes and watch requests reach different replicas as the available nodes change.</p>

<p align="center">
  <img alt="Java 25" src="https://img.shields.io/badge/Java-25-F89820?style=flat-square">
  <img alt="Maven 3.9.16" src="https://img.shields.io/badge/Maven-3.9.16-C71A36?style=flat-square">
  <img alt="Javalin 7.2.4" src="https://img.shields.io/badge/Javalin-7.2.4-1769AA?style=flat-square">
  <img alt="Gson 2.14.0" src="https://img.shields.io/badge/Gson-2.14.0-6A4BC6?style=flat-square">
  <img alt="NGINX 1.30.6" src="https://img.shields.io/badge/NGINX-1.30.6-009639?style=flat-square">
  <img alt="Consul 2.1.0" src="https://img.shields.io/badge/Consul-2.1.0-CA2171?style=flat-square">
</p>

<p align="center">
  <a href="#build-and-run">Quick start</a> ·
  <a href="#http-contract">HTTP contract</a> ·
  <a href="#explanatory-video">Video demo</a> ·
  <a href="#verification-and-tests">Tests</a>
</p>

## Table of contents

|     | Section |     | Section |
| :-: | ------- | :-: | ------- |
| 1 | [Objective](#objective) | 5 | [Structure and responsibilities](#structure-and-responsibilities) |
| 2 | [Requirements and dependencies](#requirements-and-dependencies) | 6 | [Versions and commit history](#versions-and-commit-history) |
| 3 | [Build and run](#build-and-run) | 7 | [Verification and tests](#verification-and-tests) |
| 4 | [HTTP contract](#http-contract) | 8 | [Explanatory video](#explanatory-video) |

## Objective

Expose a fixed movie catalog through two public routes, each backed by its own group of Java replicas. NGINX routes each request to the corresponding group and distributes requests among its available replicas. Consul registers the replicas, checks their health, and provides their addresses and ports through DNS SRV records.

The Java client keeps querying the same two URLs while a replica is stopped and a new one is started. The `X-Node` response header identifies the replica that served each request.

## Requirements and dependencies

| Requirement or dependency | Version | Purpose |
| --- | --- | --- |
| JDK | 25 | Compile and run both Java modules, which target Java 25 |
| Maven | 3.9.16 | Build the service and client JARs |
| Docker Compose | 5.6.0 | Run NGINX and Consul |
| Bash | 5.2.26 | Run the replica startup script |
| Javalin | 7.2.4 | Serve the HTTP endpoints |
| Gson | 2.14.0 | Serialize the catalog and Consul registration payload |
| NGINX | 1.30.6 | Route and balance requests using DNS SRV |
| Consul | 2.1.0 | Register, check, and discover replicas |

## Build and run

Start Docker Desktop and open a terminal with `java`, `mvn` and `docker` on `PATH`. Check that Apache Maven 3.9.16 is using JDK 25 or later before building both modules.

```bash
git clone https://github.com/ikigachi/kata5.git
cd kata5
git switch master
mvn --version
mvn -f movie-service/pom.xml package
mvn -f movie-client/pom.xml package
```

From the repository root in Git Bash, start the deployment and leave the terminal open:

```bash
cd load-balancer
bash start.sh
```

In a second terminal at the repository root, run the client:

```bash
java -jar movie-client/target/movie-client-1.0.jar
```

The client alternates between both public routes and prints the route, responding node, and JSON body. On startup, wait for the health checks and DNS discovery before comparing replies.

### Network topology

| Component | Address or port | Role |
| --- | --- | --- |
| NGINX | `127.0.0.1:8080` on the host → `80` in the container | Public HTTP entry point |
| Consul HTTP API | `127.0.0.1:8500` on the host → `8500` in the container | Replica registration and health queries |
| Consul DNS | `consul:8600` inside the Compose network | NGINX resolver for SRV records |
| Movie replicas | `8081`–`8084` on the host | Two initial replicas per group |

NGINX and Consul share the Compose network. The Java replicas run on the host, listen on `0.0.0.0`, and register `host.docker.internal` so both containers can reach them. Each upstream uses a shared `zone`, the Consul `resolver`, and `server` with `service` and `resolve` to update its destinations from DNS.

## HTTP contract

| Public route | NGINX upstream | Consul service | Initial replicas |
| --- | --- | --- | --- |
| `GET /api/v1/movies/` | `movies_v1` | `movie_service_v1` | `movie-v1-a:8081`, `movie-v1-b:8082` |
| `GET /api/v2/movies/` | `movies_v2` | `movie_service_v2` | `movie-v2-a:8083`, `movie-v2-b:8084` |

Both routes return HTTP `200` with the same `application/json` catalog whenever a replica serves the request. Each movie has an `id`, `title`, and release `year`. `X-Node` identifies the replica, and NGINX adds `X-Backend` with the upstream address. On each replica, `GET /health` returns `200 OK` with the body `OK` for Consul's health check.

```bash
curl -i http://localhost:8080/api/v1/movies/
curl -i http://localhost:8080/api/v2/movies/
```

```json
[
  {"id": 1, "title": "The Matrix", "year": 1999},
  {"id": 2, "title": "Inception", "year": 2010},
  {"id": 3, "title": "Interstellar", "year": 2014}
]
```

## Structure and responsibilities

| Component | Responsibility |
| --- | --- |
| [`movie-service`](movie-service) | `Main` creates the fixed catalog of `Movie` records and starts the replica. `WebserviceConfig` groups the startup settings and validates the required fields and port range. `Webservice` exposes the catalog and health endpoints and registers the replica in Consul. |
| [`movie-client`](movie-client) | Its `Main` repeatedly calls both public routes and prints the route, `X-Node`, and JSON response. |
| [`load-balancer`](load-balancer) | `compose.yaml` starts NGINX and Consul, `webservice.conf` maps each route to its upstream, `start.sh` launches the four replicas, and `check` lists the Consul health URLs. |

## Versions and commit history

| Branch | Catalog | Service, deployment, and client commits |
| --- | --- | --- |
| [`master`](https://github.com/ikigachi/kata5/tree/master) | Movies, the final version | `8c627b6`, `e501112`, `a39b1bb` |
| [`book-version`](https://github.com/ikigachi/kata5/tree/book-version) | Books | `1dca936`, `2cfe3b5`, `ddaff00` |
| [`videogame-version`](https://github.com/ikigachi/kata5/tree/videogame-version) | Videogames | `93df4fd`, `daf3c1c`, `b8363ad` |

The branches use the same deployment pattern. The catalog data, replica IDs, routes, and service names vary by branch. To run another branch, stop the current deployment first, then use that branch's service and client modules with its `load-balancer/start.sh`. All three deployments use the same host ports.

## Verification and tests

1. **Check the initial distribution.** Leave the client running. Look for `movie-v1-a` and `movie-v1-b` on v1, and `movie-v2-a` and `movie-v2-b` on v2. Compare the JSON and confirm it is the same from every replica.
2. **Remove one replica.** In PowerShell, identify the process for `movie-v1-a`. Substitute its actual process ID in the second command:

   ```powershell
   Get-CimInstance Win32_Process -Filter "Name = 'java.exe'" |
       Where-Object { $_.CommandLine -like '*movie-service-1.0.jar*movie-v1-a*' } |
       Select-Object ProcessId, CommandLine
   ```

   ```text
   Stop-Process -Id <PID>
   ```

   Wait for Consul to report only one passing v1 replica and for NGINX to refresh its DNS results. The client should show only `movie-v1-b` on v1 while v2 still uses both replicas.

3. **Add a new replica.** From the repository root, start `movie-v1-c` on port `8085` in a separate terminal with the existing Consul service name:

   ```bash
   java -jar movie-service/target/movie-service-1.0.jar movie-v1-c 0.0.0.0 8085 http://localhost:8500 movie_service_v1
   ```

   Keep the same client and NGINX running. Once Consul reports the new replica as passing and NGINX refreshes its DNS results, the v1 route should use `movie-v1-b` and `movie-v1-c`. The v2 nodes should remain the same.

```bash
curl 'http://localhost:8500/v1/health/service/movie_service_v1?passing=true'
curl 'http://localhost:8500/v1/health/service/movie_service_v2?passing=true'
```

The replica health check runs every five seconds with a two-second timeout. NGINX uses a five-second DNS cache, so allow both updates to take effect before checking which nodes respond.

### Observed results

Three fresh integration runs on `master` used the same `movies_v1` and `movies_v2` upstreams. In each run the same Java client process kept querying both URLs, the catalog matched across replicas, and NGINX stayed up without a reload.

| Stage | Nodes seen on v1 | Nodes seen on v2 | Responses checked (runs 1 / 2 / 3) |
| --- | --- | --- | --- |
| Initial | `movie-v1-a`, `movie-v1-b` | `movie-v2-a`, `movie-v2-b` | 10 / 12 / 10 |
| After removing `movie-v1-a` | `movie-v1-b` | `movie-v2-a`, `movie-v2-b` | 10 / 11 / 11 |
| After adding `movie-v1-c` | `movie-v1-b`, `movie-v1-c` | `movie-v2-a`, `movie-v2-b` | 10 / 12 / 11 |

### Stop the deployment

Stop the client, the added replica, and `start.sh` in their respective terminals. If any background Java replicas are still running, list them and stop the corresponding process IDs as in the removal step. From the repository root, stop the containers:

```bash
docker compose -f load-balancer/compose.yaml down
```

## Explanatory video

<a href="https://youtu.be/f8_ZYqRtuII"><img src="https://i.ytimg.com/vi/f8_ZYqRtuII/maxresdefault.jpg" alt="Kata 5 · Dynamic Load Balancing video" width="480"></a>

[Watch the explanatory video on YouTube](https://youtu.be/f8_ZYqRtuII).
