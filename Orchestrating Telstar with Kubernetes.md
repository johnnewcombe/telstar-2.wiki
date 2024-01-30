# Orchestrating Telstar with Kubernetes

## Contents

* [Introduction](home)
* [Installing Telstar](Installing Telstar)
* [Configuration Options](Configuration Options)
* [Example Content](Example Content)
* [Frames](Frames)
* [Frame Schema](Frame Schema)
* [Telstar Markup](Markup)
* [Implementing Response Frames](Implementing Response Frames)
* [Minitel Support](Minitel)
* [Frame Routing](Routing)
* [Telesoftware](Telesoftware)
* [Telstar Viewdata Client](Telstar Viewdata Client)
* [The Telstar API](The Telstar API)
* [Managing Telstar with Portainer](Managing Telstar with Portainer)
* [Orchestrating Telstar with Docker Compose](Orchestrating Telstar with Docker Compose)
* [Differences Between Version 1.x and 2.x](Version Differences)

# Using Kubernetes

Although not officially supported, Telstar can be managed by Kubernetes if required and the following configuration files present an example of how this could be achieved using either Node ports or a cloud provider's Load Balancer.

### Telstar Namspace

    {
      "apiVersion": "v1",
      "kind": "Namespace",
      "metadata": {
        "name": "telstar",
        "labels": {
          "name": "telstar"
        }
      }
    }
    
### Telstar Server

    apiVersion: v1
    kind: Service
    metadata:
      name: telstar-server
      namespace: telstar
      labels:
        app: telstar-server
    spec:
      type: NodePort
      ports:
      - port: 25232
        nodePort: 30000
        protocol: TCP
      selector:
        app: telstar-server
    #spec:
    #  type: LoadBalancer
    #  ports:
    #    - port: 6502
    #      name: load-balancer
    #  selector:
    #    app: telstar-server
    ---
    apiVersion: v1
    kind: PersistentVolumeClaim
    metadata:
      name: telstar-pvc
      namespace: telstar
    spec:
      accessModes:
      - ReadWriteOnce
      resources:
        requests:
          storage: 1Gi
      storageClassName: do-block-storage
    ---
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: telstar-server
      namespace: telstar
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: telstar-server
      minReadySeconds: 10
      strategy:
        type: RollingUpdate
        rollingUpdate:
          maxUnavailable: 1
          maxSurge: 1
      template:
        metadata:
          labels:
            app: telstar-server # this label matches the services label selector
        spec:
          containers:
          - name: telstar-server
            image: johnnewcombe/telstar:amd64-2.0-RC3.4
            args: ["server", "--init", "--port", "6512"]
            ports:
            - containerPort: 25232
            env:
              - name: TELSTAR_SERVER
                value: "KEATS"
              - name: TELSTAR_DBCOLLECTION
                value: "primary"
            volumeMounts:
            - mountPath: "/opt/telstar/volume"
              name: telstar-volume
          volumes:
            - name: telstar-volume
              persistentVolumeClaim:
                claimName: telstar-pvc

# Mongob

    apiVersion: v1
    kind: Service
    metadata:
      name: telstar-mongo
      namespace: telstar
      labels:
        app: telstar-mongo
    spec:
      type: NodePort
      ports:
      - port: 27017
        nodePort: 30001
        protocol: TCP
      selector:
        app: telstar-mongo
    ---
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: telstar-mongo
      namespace: telstar
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: telstar-mongo
      minReadySeconds: 10
      strategy:
        type: RollingUpdate
        rollingUpdate:
          maxUnavailable: 1
          maxSurge: 1
      template:
        metadata:
          labels:
            app: telstar-mongo # this label matches the services label selector
        spec:
          containers:
          - name: telstar-mongo
            image: mongo
            ports:
            - containerPort: 27017
            env:
              - name: MONGO_INITDB_ROOT_USERNAME
                value: "mongoadmin"
              - name: MONGO_INITDB_ROOT_PASSWORD
                value: "secret"
