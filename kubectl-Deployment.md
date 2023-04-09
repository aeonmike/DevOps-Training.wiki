# Create a ConfigMap to store the HTML files:


```
nano configmap.yaml
```

copy and paste the code below

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-html
data:
  index.html: |
    <html>
      <head>
        <title>Welcome to my website</title>
      </head>
      <body>
        <h1>Hello World!</h1>
      </body>
    </html>
```

# Create a PersistentVolumeClaim to claim a persistent volume for the nginx data:

```
nano pvc.yaml
```

copy and paste the code below


```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nginx-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

# Create a Deployment to deploy the nginx container with the HTML files and persistent storage:


```
nano deployment.yaml
```

copy and paste the code below


```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 5
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 443
        volumeMounts:
        - name: html-volume
          mountPath: /usr/share/nginx/html
        - name: data-volume
          mountPath: /data
      volumes:
      - name: html-volume
        configMap:
          name: nginx-html
      - name: data-volume
        persistentVolumeClaim:
          claimName: nginx-pvc
```

# Create a Service to expose the nginx deployment on port 443:


```
nano service.yaml
```

copy and paste the code below



```
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - name: https
      port: 443
      targetPort: 443
  type: ClusterIP
```

# Apply the YAML files:

```
kubectl apply -f configmap.yaml
kubectl apply -f pvc.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

This will create a ConfigMap named nginx-html to store the HTML files, a PersistentVolumeClaim named nginx-pvc to claim a persistent volume for the nginx data, a Deployment named nginx-deployment to deploy the nginx container with the HTML files and persistent storage, and a Service named nginx-service to expose the nginx deployment on port 443. The deployment will have 5 replicas.

You can access the nginx server by finding the IP address of the Service:

```
kubectl get service nginx-service
```

And then accessing it via HTTPS on port 443.