## Troubleshooting:
# 1. ImagePullBackOff,,ErrImagePull InvalidImageName

Problem: Kubernetes Pod failed to pull the Docker image.

Root Cause:Forgot to specify the `v1` image tag in `deployment.yaml`.

Solution: Updated the image name with the correct tag in deployment.yaml


# Commands used:


- kubectl describe deployment go-web-app
- docker images
- kubectl apply -f k8s/manifestsdeployment.yaml
- kubectl get pods

Learning: Always specify the correct Docker image name and tag in Kubernetes Deployment YAML files.


# 2.Problem: Kubernetes deployment failed due to incorrect YAML indentation.
Solution: Fixed the indentation and reapplied the deployment using kubectl apply -f k8s/deployment.yaml .

# 3.  NodePort Connection Failed

Problem: Application was not accessible through the NodePort eveen nodes show Ready.

Root Cause: AWS EC2 Security Group did not allow inbound traffic on required NodePort (30470).

Solution: Added an inbound Custom TCP rule for  port 30470 with My IP as the source.

Verification: Successfully accessed the application using the worker node's public IP and NodePort(100.55.154.227:30470).

# 4.Accessing `go-web-app.local(my app host)` resulted in `DNS Not Found`.

reason-The local hostname was not mapped to the AWS Load Balancer IP.
# two ways we can map AWS Load Balancer IP address to the hostname in the hosts file.
1. Used `nslookup` to find the Load Balancer IP.
2. Added the IP and hostname mapping in `/etc/hosts` on Linux.
             or
1. Used `nslookup` to identify the Load Balancer IP addresses.
2. Added both IP mappings to the Windows hosts file (`C:\Windows\System32\drivers\etc\hosts`).
3. Verified hostname resolution using `go-web-app.local/courses/home`.

Result:Successfully resolved `go-web-app.local` to the Load Balancer IP addresses and accessed the application.
