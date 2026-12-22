# MicroServicesDeployment

Runs the Catalog and Order services from their published images. No Java source code is needed.

```
docker compose -f compose-deploy.yaml up -d
```

- Catalog: http://localhost:8081/swagger-ui/index.html
- Order: http://localhost:8082/swagger-ui/index.html

To stop the services and keep the Catalog data:

```
docker compose -f compose-deploy.yaml down
```

## Published packages

![Catalog package on GHCR](images/catalog-package.png)

![Order package on GHCR](images/order-package.png)

## Running containers

![Catalog and Order containers running](images/containers.png)

## Order getting a product from Catalog

![Successful Order to Catalog request in Swagger](images/order-to-catalog.webp)

## Questions

**1. Why does the workflow run Maven before building the Docker image?**

The Dockerfile copies the JAR from the target folder, so Maven has to create it first. It also runs the tests, so the image isn't published if they fail.

**2. Why can the deployment repository run the application without source code?**

The images already contain Java and the built apps. The Compose file only tells Docker which images to download from GHCR and how to run them.

**3. Why does Order use catalog rather than localhost?**

Inside the Order container, localhost is Order itself. Compose puts both containers on the same network, where Order can reach Catalog by its service name.
