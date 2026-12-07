# Go Web Application

This is a simple website written in Golang.

## Running the server

To run the server, execute the following command:

```bash
go run main.go
```

The server will start on port 8080. You can access it by navigating to `http://localhost:8080/courses` in your web browser.

## Looks like this

![Website](static/images/golang-website.png)

## Application Deployment and Access Verification

-- Exposed the Kubernetes application using a **NodePort Service** to verify application accessibility from outside the cluster.
-- Updated the AWS EC2 security group's inbound rules to allow traffic through the required NodePort.
-- Deployed and configured the **NGINX Ingress Controller** to route external traffic to the application.
-- Retrieved the Ingress LoadBalancer address and mapped it to the custom hostname `go-web-app.local` in the Windows hosts file using PowerShell with Administrator privileges.
-- Updated the Ubuntu `/etc/hosts` file to resolve `go-web-app.local` to the LoadBalancer address.
-- Used `nslookup` and browser access to verify hostname resolution and application accessibility.
-- Validated external access through both NodePort and Ingress routing.
