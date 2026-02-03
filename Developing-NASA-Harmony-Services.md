Developing a **NASA Harmony** service involves creating a backend "adapter" that can process Earth science data in the cloud using standardized APIs (like OGC Coverages). Essentially, you are building a tool that Harmony can call to perform specific tasks like subsetting, reprojecting, or reformatting.

The process generally follows these five phases:

### 1. Set Up the Local Development Environment

Before writing code, you need a local instance of Harmony to test your service.

* **Clone the Harmony Core:** Download the main [[Harmony repository](https://github.com/nasa/harmony)](https://github.com/nasa/harmony) to run the framework locally.
* **Prerequisites:** Ensure you have **Docker Desktop**, **Kubernetes** (enabled in Docker Desktop or via Minikube), and `kubectl` installed.
* **Bootstrap:** Use the provided scripts (e.g., `./bin/bootstrap-harmony`) to start the Harmony services and database in your local Kubernetes cluster.

### 2. Create the Service Implementation

Most services use the **Harmony Service Library (Python)** to handle the "plumbing" of receiving requests and sending results.

* **Use the Template:** NASA provides a [[Harmony Service Example](https://github.com/nasa/harmony-service-example)](https://github.com/nasa/harmony-service-example) as a blueprint.
* **Define Your Logic:** Write the code that performs the actual transformation (e.g., using libraries like GDAL, Xarray, or NetCDF4).
* **Library Integration:** Use the `harmony-service-lib-py` to parse the incoming Harmony message, which contains the STAC (SpatioTemporal Asset Catalog) items and user-requested parameters (bounding box, format, etc.).

### 3. Containerize the Service

Harmony runs backend services as Docker containers.

* **Build the Image:** Create a `Dockerfile` that packages your code and its dependencies (often via Conda).
* **Dockerize:** Run `make build-image` to create a local image.
* **Test Locally:** Verify the container can start and respond to the Harmony "service-runner" within your local Kubernetes environment.

### 4. Configure Harmony to Recognize Your Service

You must tell Harmony which data collections your service supports and how to invoke it.

* **Modify `services.yml`:** Update the `services-uat.yml` (for testing) or `services-prod.yml` file in the Harmony core repository.
* **Key Parameters:** Define the service name, the Docker image/tag to use, and the **capabilities** it provides (e.g., `subsetting: true`, `reprojection: true`).
* **Link to CMR:** Associate your service with specific **Collection Concept IDs** from the Common Metadata Repository (CMR).

### 5. Deployment and Registration

Once tested locally, the service is promoted through NASA's environments.

* **Push to ECR:** Upload your Docker image to the Amazon Elastic Container Registry (ECR).
* **Update Tags:** Use Harmony's [[service-deployment API](https://github.com/nasa/harmony/blob/main/docs/guides/managing-existing-services.md)](https://github.com/nasa/harmony/blob/main/docs/guides/managing-existing-services.md) to update the backend image tag in the UAT or Production environments.
* **Validation:** Confirm the service is discoverable via the `capabilities` endpoint (e.g., `https://harmony.earthdata.nasa.gov/{collectionId}/capabilities`).

---

Would you like me to find specific documentation on using the **Harmony Service Library (Python)** for your code?