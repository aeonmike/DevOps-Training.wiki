# Exposing Kubernetes  services with MetalLB and Nginx ingress controller

In bare-metal environments, a Kubernetes service can be exposed in many ways. I will present the way of using MetalLB and Nginx ingress controller to forward traffic from outside your cluster to the right pod.

As my cluster is not public cloud-dependent, one crucial feature that our cluster lacks is load-balancing. Load balancers are in charge of redirecting incoming network traffic to the node hosting the pods. They redistribute the traffic load of the cluster, providing an effective way to prevent node overload.

To implement this functionality in the cluster, we will use Nginx ingress controller together with MetalLB which serves as a compatible replacement for public cloud-based Load balancers. Ingress is very useful component for having a single entrypoint of contact between the network and the cluster. MetalLB offers load-balancing for external services and combined with an ingress controller, it provides a stateful layer between the network and the services.

First, confirm if your Kubernetes cluster is responsive and you're able to use kubectl cluster management command-line tool.

```
$ kubectl cluster-info
```

Kubernetes master is running at https://rancher.pross.services/k8s/clusters/c-8ppkc
KubeDNS is running at https://rancher.pross.services/k8s/clusters/c-8ppkc/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

You can refer the previous post for cluster installation guide.


# Next, download the MetalLB repository using the below command on the control-plane node.

#DEMO

```
$ git clone https://github.com/metallb/metallb.git
```

Change the current working directory to the repo you just cloned.

```
$ cd ~/metallb
```

Jump through many folders to manifests location.

```
$ cd /config/manifests
```

To install MetalLB in your Kubernetes cluster, the following manifest must be deployed on the master node.

```
$ kubectl apply -f metallb-native.yaml
```

```
namespace/metallb-system created
customresourcedefinition.apiextensions.k8s.io/addresspools.metallb.io configured
customresourcedefinition.apiextensions.k8s.io/bfdprofiles.metallb.io configured
customresourcedefinition.apiextensions.k8s.io/bgpadvertisements.metallb.io configured
customresourcedefinition.apiextensions.k8s.io/bgppeers.metallb.io configured
customresourcedefinition.apiextensions.k8s.io/communities.metallb.io configured
customresourcedefinition.apiextensions.k8s.io/ipaddresspools.metallb.io configured
customresourcedefinition.apiextensions.k8s.io/l2advertisements.metallb.io configured
serviceaccount/controller created
serviceaccount/speaker created
role.rbac.authorization.k8s.io/controller created
role.rbac.authorization.k8s.io/pod-lister created
clusterrole.rbac.authorization.k8s.io/metallb-system:controller configured
clusterrole.rbac.authorization.k8s.io/metallb-system:speaker unchanged
rolebinding.rbac.authorization.k8s.io/controller created
rolebinding.rbac.authorization.k8s.io/pod-lister created
clusterrolebinding.rbac.authorization.k8s.io/metallb-system:controller unchanged
clusterrolebinding.rbac.authorization.k8s.io/metallb-system:speaker unchanged
secret/webhook-server-cert created
service/webhook-service created
deployment.apps/controller created
daemonset.apps/speaker created
validatingwebhookconfiguration.admissionregistration.k8s.io/metallb-webhook-configuration configured
```

# We inspect the components deployed under the metallb-system namespace if the installation of MetalLB was successful.

```
$ kubectl get all -n metallb-system
NAME                              READY   STATUS    RESTARTS   AGE
pod/controller-5ffbb87659-dvpjk   1/1     Running   0          14m
pod/speaker-gxf8p                 1/1     Running   0          14m
pod/speaker-h4k98                 1/1     Running   0          14m
pod/speaker-vtb95                 1/1     Running   0          14m
```

```
NAME                      TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)   AGE
service/webhook-service   ClusterIP   10.103.130.181   <none>        443/TCP   14m
```

```
NAME                     DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR            AGE
daemonset.apps/speaker   3         3         3       3            3           kubernetes.io/os=linux   14m
```

```
NAME                         READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/controller   1/1     1            1           14m
```

```
NAME                                    DESIRED   CURRENT   READY   AGE
replicaset.apps/controller-5ffbb87659   1         1         1       14m
```

The installation manifest does not include a configuration file. All MetalLB components are started, but will remain in idle state until you define and deploy necessary configurations.

All the IPs allocated via IPAddressPool contribute to the pool of IPs that MetalLB uses to assign IPs to services. Let's create a resource file, for example in my case I will give the pool control over IP range 172.16.14.80-172.16.14.90. The allocated addresses must be part of the host network of our cluster and unique. In order to advertise the IP coming from an IPAddressPool, an L2Advertisement instance must be associated to the IPAddressPool.

```
$ vim ~/metallb/ipaddress_pools.yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: first-pool
  namespace: metallb-system
spec:
  addresses:
  - 172.16.14.80-172.16.14.90
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: l2-advert
  namespace: metallb-system
```

To apply this configuration, run the following command.

```
$ kubectl apply -f ~/metallb/ipaddress_pools.yaml
```

```
ipaddresspool.metallb.io/first-pool created
l2advertisement.metallb.io/l2-advert created
```

Once configuration is deployed, list the created IPAddressPool and L2Advertisement.

```
$ kubectl get ipaddresspools.metallb.io -n metallb-system
NAME         AUTO ASSIGN   AVOID BUGGY IPS   ADDRESSES
first-pool   true          false             ["172.16.14.80-172.16.14.90"]
```

```
$ kubectl get l2advertisements.metallb.io -n metallb-system
NAME        IPADDRESSPOOLS   IPADDRESSPOOL SELECTORS   INTERFACES
l2-advert     
```
                                         
We execute below kubectl command on the control-plane node to install Nginx ingress.

```
$ kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/baremetal/deploy.yaml
```

```
namespace/ingress-nginx created
serviceaccount/ingress-nginx created
serviceaccount/ingress-nginx-admission created
role.rbac.authorization.k8s.io/ingress-nginx created
role.rbac.authorization.k8s.io/ingress-nginx-admission created
clusterrole.rbac.authorization.k8s.io/ingress-nginx unchanged
clusterrole.rbac.authorization.k8s.io/ingress-nginx-admission unchanged
rolebinding.rbac.authorization.k8s.io/ingress-nginx created
rolebinding.rbac.authorization.k8s.io/ingress-nginx-admission created
clusterrolebinding.rbac.authorization.k8s.io/ingress-nginx unchanged
clusterrolebinding.rbac.authorization.k8s.io/ingress-nginx-admission unchanged
configmap/ingress-nginx-controller created
service/ingress-nginx-controller created
service/ingress-nginx-controller-admission created
deployment.apps/ingress-nginx-controller created
job.batch/ingress-nginx-admission-create created
job.batch/ingress-nginx-admission-patch created
ingressclass.networking.k8s.io/nginx unchanged
validatingwebhookconfiguration.admissionregistration.k8s.io/ingress-nginx-admission configured
```

Find the spec.type field in the ingress-nginx-controller service configuration and change it from NodePort to LoadBalancer.

```
$ kubectl edit svc ingress-nginx-controller -n ingress-nginx
```

service/ingress-nginx-controller edited



Using this command, we check if the EXTERNAL-IP field is pending or not. Normally, the first address of the MetalLB IP pool should be allocated to the ingress service.

```
$ kubectl get svc -n ingress-nginx
NAME                                 TYPE           CLUSTER-IP     EXTERNAL-IP    PORT(S)                      AGE
ingress-nginx-controller             LoadBalancer   10.97.187.62   172.16.14.80   80:31837/TCP,443:30739/TCP   46m
ingress-nginx-controller-admission   ClusterIP      10.96.2.47     <none>         443/TCP                      46m
```

Perfect!! The above output confirms that ingress resources have been created successfully.

To test that MetalLB and Nginx ingress controller work correctly, we create the manifest file named web-app-demo.yaml with following content.

```
$ vim web-app-demo.yaml
```

copy and paste the code below

```
apiVersion: v1
kind: Namespace
metadata:
  name: web
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-server
  namespace: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: hello-app
        image: gcr.io/google-samples/hello-app:2.0
        ports:
        - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: web-server-service
  namespace: web
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-web
  namespace: web
spec:
  ingressClassName: nginx
  rules:
  - host: web.example.com
    http:
      paths:
      - backend:
          service:
            name: web-server-service
            port:
              number: 8080
        path: /
        pathType: Prefix
```

When we apply this file, the Pod, Service and Ingress endpoints are deployed under the web namespace.

```
$ kubectl apply -f web-app-demo.yaml
```

```
namespace/web created
deployment.apps/web-server created
service/web-server-service created
ingress.networking.k8s.io/ingress-web created
```

Verify the application is up and running by listing all of demo application resources.

```
$ kubectl get all -n web
NAME                             READY   STATUS    RESTARTS   AGE
pod/web-server-bf9bf76b9-5jpgl   1/1     Running   0          116s
pod/web-server-bf9bf76b9-66n8g   1/1     Running   0          116s
pod/web-server-bf9bf76b9-tnjcs   1/1     Running   0          116s
```

```
NAME                         TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)   AGE
service/web-server-service   ClusterIP   10.98.58.76   <none>        80/TCP    116s

NAME                         READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/web-server   3/3     3            3           116s

NAME                                   DESIRED   CURRENT   READY   AGE
replicaset.apps/web-server-bf9bf76b9   3         3         3       116s
```

My computer and cluster instances are on the same network. We shall access the website through my computer to see if it was exposed correctly. We need to add DNS rules by appending the /etc/hosts file on my host computer.

$INGRESS_EXTERNAL_IP web.example.com
With curl, checking if the service is working as intended is done by curling the web.example.com hostname.

$ curl web.example.com
Hello, world!
Version: 2.0.0
Hostname: web-server-bf9bf76b9-tnjcs