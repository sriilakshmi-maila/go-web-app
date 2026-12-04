# Go Web Application

This is a simple website written in Golang. It uses the `net/http` package to serve HTTP requests.

## Running the server

To run the server, execute the following command:

```bash
go run main.go
```

The server will start on port 8080. You can access it by navigating to `http://localhost:8080/courses` in your web browser.

## Looks like this

![Website](static/images/golang-website.png)

# to check whether service is working or not i exposed service using nodeport mode by modifying the security group vth required external port.


# to access the application using ingress, i mapped the loadbalencer created by ingress controller IP to hostname(go-web-app.local) in the windows hostfile using powershell as administrator / using nslookup and sudo vim /etc/hosts .