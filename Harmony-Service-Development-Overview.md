Developing a **NASA Harmony service** involves creating a microservice that runs in the cloud and performs a specific data transformation on NASA's Earth science data.

The development process typically follows a specific workflow using Docker and Python libraries provided by NASA.

Here's an overview of how to develop a Harmony service:

### 1. Prerequisites and Setup
To begin developing, you'll need to set up a local environment with containerization and orchestration tools, as Harmony services are deployed via Docker and run on Kubernetes.

* **Tools:** Ensure you have a running **Docker** instance (like Docker Desktop), a local **Kubernetes** cluster (e.g., Minikube, or the one built into Docker Desktop), and necessary command-line tools like `kubectl` and `openssl`.
* **Environment:** It is highly recommended to use the provided **Harmony Service Library** (`harmony-service-lib-py`) in Python, as it simplifies integration with the Harmony API.
* **Authentication:** You will need an **Earthdata Login (EDL)** account and a token, as this is required to access the data and services.

### 2. Service Development Steps

#### A. Build Your Service Logic
The core of your service is the code that performs the desired transformation (e.g., subsetting, reprojecting, calculating a new product).

* **Code Base:** NASA provides a reference repository like the `harmony-service-example` on GitHub. This repository demonstrates how to structure your service to interact with Harmony's data inputs and outputs.
* **Transformation:** You write Python code, often utilizing standard geospatial libraries like GDAL, to implement the data transformation you want your service to provide.

#### B. Containerize the Service
Your service must be packaged into a **Docker image** so it can be deployed and run consistently in the cloud environment.

* **Dockerfile:** You write a `Dockerfile` that specifies the operating system, the necessary dependencies (like your Python environment and libraries), and your service code.
* **Build the Image:** You use Docker commands to build the image, which includes installing the Harmony Service Library.

#### C. Deploy and Test Locally
Before pushing to the main Harmony environment, you test your container locally.

* **Local Harmony Instance:** You can run a local instance of Harmony within your Kubernetes cluster to test your service.
* **Testing:** You submit requests to your local Harmony instance to ensure the service correctly retrieves data, performs the transformation, and returns the output.

### 3. Submission and Integration

Once fully tested, you can deploy (publish) your Docker image to a container registry like **Amazon ECR**. The final step is to integrate your service configuration with the main Harmony system.

By adhering to NASA's established patterns and using the Harmony Service Library, you ensure your service can be chained with other transformations and provide analysis-ready data to the user community.

