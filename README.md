CI/CD Pipeline Integration Project - Persistent Application Database

The Flask application demonstrates the persistence of a visit counter in Redis.
Redis uses a Docker named volume in redis-data and append-only persistence to retain the counter even if the container is removed and recreated.

To deploy, run the following commands in the project directory:
1. terraform init
2. terraform validate
3. terraform plan
4. terraform apply

To test, run: 
1. docker ps 
2. docker exec redis redis-cli ping 
3. curl http://localhost:5000
4. curl http://localhost:5000   #repeat as many times as you'd like
5. docker exec redis redis-cli GET visits   #displays visit count
6. docker rm -f redis   #removes redis container
7. docker ps   #verify redis was removed
8. terraform apply   #recreate redis
9. docker exec redis redis-cli GET visits
10. curl http://localhost:5000

The counter value is preserved.

To destroy, run:
terraform destroy

The GitHub Actions Workflow automates the deployment process when changes are pushed to the main branch.
The workflow uses a self-hosted GitHub Actions runner with Docker access.

The pipeline performs the following steps:
1. Checks out the repository.
2. Verifies that Docker is available.
3. Sets up Terraform.
4. Initializes and validates the Terraform configuration.
5. Builds the Flask application Docker image.
6. Generates a Terraform deployment plan.
7. Applies the Terraform configuration to deploy the application.

To trigger the workflow, make and push a change using the following commands in the project directory:
1. git add .
2. git commit -m "Update Project"
3. git push origin main

The Actions tab on GitHub monitors the workflow execution. To run your self-hosted runner, use: ./run.sh in its directory.
