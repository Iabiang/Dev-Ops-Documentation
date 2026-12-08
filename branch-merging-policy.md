# Deployment Flow

![Process flow](images/process_flow_diagram.png)

In our deployment flow, we've adopted a modern and modular approach to deploying our application using Docker containers. Each step in the flow represents the launch and build of a specific component, either a microservice or microfrontend, in a Docker container. Let's break down the key elements of this deployment flow:

### Build Microfrontend and Microservices One at a Time

Each component is launched independently in its Docker container. This approach offers numerous benefits:

- **Isolation:** Each component runs in isolation within its container, reducing the risk of conflicts or dependencies affecting other components. This isolation allows for independent development, testing, and deployment.

- **Resource Efficiency:** Docker containers are resource-efficient, sharing the host operating system's resources while remaining lightweight. This maximizes resource utilization on our infrastructure.

- **Scalability:** We can scale each component independently based on its specific resource requirements and load, ensuring optimal performance and responsiveness.

- **Faster Builds:** Builds that do not compete for resources tend to complete faster. This means quicker feedback for developers, accelerating the development cycle.

- **Better Use of CI/CD Pipelines:** Continuous integration/continuous deployment (CI/CD) pipelines can be better utilized when builds are isolated. This helps maintain a smooth and efficient pipeline for automated testing and deployment.

- **Testing and Quality Control:** The modular approach simplifies testing. We can conduct focused tests, including unit tests, integration tests, and end-to-end tests, for each component, ensuring high code quality.

- **Effective Troubleshooting**: If an issue arises during a build, troubleshooting becomes more straightforward when the build process is isolated. Developers can pinpoint problems more easily.

- **Resource Optimization**: By allocating resources only when needed, you can optimize resource usage overall. Idle or underutilized resources are minimized.


### Environment Configuration

Throughout the flow, we set environment variables such as `SECRET`, `googleKey`, and `SERVER_URI`. These variables are essential for configuring each component with the necessary credentials and connection details.

### Restarting Nginx

Finally, we restart the Nginx container to apply any changes made during the deployment process. Nginx often serves as a reverse proxy or load balancer, ensuring that incoming requests are routed correctly to the appropriate components.

Fig: This diagram illustrates a typical architecture for running microfrontends and microservices in Docker containers within a Docker host (server)

              +---------------------------------------------------------+
              |                    Docker Host (Server)                 |
              +---------------------------------------------------------+
                                            |
                                            v
              +---------------------------------------------------------+
              |                      Docker Engine                      |
              +---------------------------------------------------------+
                                            |
                                            v
              +----------------------------------------------------------+
              |                                                          |
              |   +------------------------+   +----------------------+  |
              |   |                        |   |                      |  |
              |   |  Microfrontend 1       |   |  Microservice 1      |  |
              |   |                        |   |                      |  |
              |   |  Docker Container 1    |   |  Docker Container 1  |  |
              |   |                        |   |                      |  |
              |   +------------------------+   +----------------------+  |
              |                                                          |
              |   +------------------------+   +----------------------+  |
              |   |                        |   |                      |  |
              |   |  Microfrontend 2       |   |  Microservice 2      |  |
              |   |                        |   |                      |  |
              |   |  Docker Container 2    |   |  Docker Container 2  |  |
              |   |                        |   |                      |  |
              |   +------------------------+   +----------------------+  |
              |                                                          |
              |                                                          | 
              |   +------------------------+   +----------------------+  |
              |   |                        |   |                      |  |
              |   |  ...                   |   |  ...                 |  |
              |   |                        |   |                      |  |
              |   |  Docker Container ...  |   |  Docker Container ...|  |
              |   |                        |   |                      |  |
              |   +------------------------+   +----------------------+  |
              |                                                          |
              +----------------------------------------------------------+

### Conclusion
This deployment flow aligns with modern DevOps practices, emphasizing modularity, scalability, resource efficiency, and isolation. It enables us to develop and deploy components independently, ensuring a flexible and responsive application environment. By utilizing Docker containers and automated processes, we streamline development and deployment, contributing to a more efficient and reliable software delivery pipeline.



## Why Building Docker Microfrontends and Microservices Together Takes Longer

In a microservices architecture, it's common to break down the application into smaller, loosely-coupled components known as microservices. Similarly, for frontend development, microfrontends enable teams to work on isolated parts of the user interface. While running these microservices and microfrontends in separate Docker containers provides numerous benefits, there are situations where building them all together may result in longer build times. Here's why:

### 1. Increased Complexity

When building microfrontends and microservices together, you are dealing with a more complex system that consists of multiple interconnected components. This complexity can lead to longer build times because:

- Dependencies between microservices and microfrontends must be resolved and built in the correct order.
- Integration tests and validations may take longer to ensure that the combined system works as expected.

### 2. Resource Contention

Running multiple builds simultaneously, especially when microservices and microfrontends are built together, can strain the available computing resources, including CPU and memory. This can result in resource contention, slowing down the build process as each component competes for resources.

### 3. Parallelization Challenges

Building microfrontends and microservices separately allows for parallelization, where each component can be built in isolation, taking advantage of multi-core processors. Building them all together may require sequential execution, increasing the overall build time.

### 4. Larger Build Context

Building microservices and microfrontends together often involves a larger build context. This means that more code and dependencies are considered during the build process. Consequently, Docker images may be larger, requiring more time for image creation, storage, and transfer.

### 5. Interdependent Changes

When microservices and microfrontends are tightly integrated and frequently change together, building them separately can lead to discrepancies between the versions. Building them together ensures consistency, but it may involve additional time to synchronize changes and dependencies.

### Conclusion

While there are valid reasons for building microfrontends and microservices together, it's important to be aware that this approach can result in longer build times due to increased complexity, resource contention, parallelization challenges, larger build context, and the need to synchronize interdependent changes. Careful planning and optimization strategies can help mitigate these challenges and strike a balance between build speed and system integrity.

---



# GitHub Merging Strategy
Control flow for merging from the dev branch to the uat branch
```
                         +------------------+
                         |                  |
                         |  GitHub Actions  |
                         |    Workflow      |
                         |                  |
                         +--------+---------+
                                  |
                                  v
                       +----------+----------+
                       |                     |
                       |   Conditional Check |
                       |                     |
                       +----+------------+---+
                                   |
                                   v
              +------------------------------------+
              |                                    |
              | [ ${{ github.head_ref }} != "dev"] |  (Branch being merged into
              |          &&                        |     from another branch)
              |  [ ${{ github.base_ref }} == "uat" |  (Merging into "uat" branch)
              |          ]                         |
              |                                    |
              +-----------------+------------------+
                                |
                                v
                +-----------------------------+
                |                             |
                |  echo "Merge requests to    |
                |  uat branch are only allowed|  (Error message)
                |  from dev branch."          |
                |                             |
                +-----------------------------+
                                |
                                v
                +-----------------------------+
                |             exit 1          |
                +-----------------------------+

```


The provided code snippet serves as a conditional check within a GitHub Actions workflow. Its purpose is to enforce a specific branch merging policy. It verifies that merge requests to the "uat" branch are only allowed when they originate from the "dev" branch. 

The conditional check examines two conditions:
- It checks if the `github.head_ref` is not equal to "dev" (indicating that the branch being merged into "uat" is not "dev").
- It verifies if the `github.base_ref` is equal to "uat" (meaning that the merge is targeting the "uat" branch).

If both conditions are met, indicating that the branch being merged is not "dev" and is targeting "uat," the code echoes an error message and exits the workflow with an exit code of 1, thereby preventing the merge from proceeding.

Similarly this `Branch Restriction` The policy restricts merges into the "main" branch to only originate from the "uat" branch. This ensures that code changes introduced to the "main" branch have been tested and validated in the UAT environment before being deployed.

## Branch Merging Policy

- **Policy Enforcement:** The code ensures that only "dev" branch merges into "uat" are allowed, enforcing a controlled branching strategy for thorough testing.
  
- **Quality Assurance:** It promotes quality by permitting tested code from "dev" into "uat," reducing the risk of untested or unstable code in UAT.
  
- **Workflow Control:** This code acts as a gatekeeper, ensuring workflow integrity by permitting merges only when specific conditions are met.
  
- **Error Messaging:** It provides clear error messages for policy violations, aiding developer understanding.
  
- **Workflow Efficiency:** It streamlines the workflow by preventing non-conforming merges.
  
- **Automation:** The code operates within GitHub Actions, automating policy checks for consistent enforcement.
