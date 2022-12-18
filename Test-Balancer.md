- http-echo.yaml
```yaml

apiVersion: v1
kind: Pod
metadata:
  name: echo-v1
  labels:
    app: test
    version: v1
    name: echo-v1
spec:
  containers:
    - name: echo
      image: hashicorp/http-echo
      command: ["/http-echo"]
      args: ["-text", "hello world v1"]
      ports:
        - containerPort: 5678
---
apiVersion: v1
kind: Pod
metadata:
  name: echo-v2
  labels:
    app: test
    version: v2
    name: echo-v2
spec:
  containers:
    - name: echo
      image: hashicorp/http-echo
      command: ["/http-echo"]
      args: ["-text", "hello world v2"]
      ports:
        - containerPort: 5678
---
apiVersion: v1
kind: Pod
metadata:
  name: echo-v3
  labels:
    app: test
    version: v3
    name: echo-v3
spec:
  containers:
    - name: echo
      image: hashicorp/http-echo
      command: ["/http-echo"]
      args: ["-text", "hello world v3"]
      ports:
        - containerPort: 5678
```

- balancer-example.yaml

```yaml
apiVersion: exposer.netlops.com/v1alpha1
kind: Balancer
metadata:
  name: balancer-example
spec:
  ports:
    # This is a frontend service for handling all input requests.
    # Thus, the targetPort is the port exposed by the target backend containers.
    - name: http
      port: 80
      targetPort: 5678
  selector:
    # for selecting a group of related backends
    app: test
  backends:
    - name: v1
      weight: 40
      selector:
        # for selecting a group of related backends
        version: v1
    - name: v2
      weight: 20
      selector:
        # for selecting a group of related backends
        version: v2
    - name: v3
      weight: 40
      selector:
        # for selecting a group of related backends
        version: v3

```

```sell

controlplane $ kubectl get pods 
NAME                                     READY   STATUS    RESTARTS   AGE
balancer-exampleproxy-6dc5b4c758-js6xt   1/1     Running   0          2m35s
echo-v1                                  1/1     Running   0          3m38s
echo-v2                                  1/1     Running   0          3m38s
echo-v3                                  1/1     Running   0          3m38s
controlplane $ kubectl get svc
NAME                          TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)   AGE
balancer-example              ClusterIP   10.103.30.12     <none>        80/TCP    2m40s
balancer-example-v1-backend   ClusterIP   10.102.201.190   <none>        80/TCP    2m40s
balancer-example-v2-backend   ClusterIP   10.105.148.72    <none>        80/TCP    2m40s
balancer-example-v3-backend   ClusterIP   10.109.193.103   <none>        80/TCP    2m40s
kubernetes                    ClusterIP   10.96.0.1        <none>        443/TCP   34d
controlplane $ curl 10.102.201.190
hello world v1
controlplane $ curl 10.105.148.72
hello world v2
controlplane $ curl 10.109.193.103
hello world v3
controlplane $ 
controlplane $ curl 10.103.30.12
hello world v1
controlplane $ curl 10.103.30.12
hello world v3
controlplane $ curl 10.103.30.12
hello world v1
controlplane $ curl 10.103.30.12
hello world v3
controlplane $ curl 10.103.30.12
hello world v2
controlplane $ 
```