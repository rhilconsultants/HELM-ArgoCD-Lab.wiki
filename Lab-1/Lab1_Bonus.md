# HELM-ArgoCD-Lab1-Bonus

## In this lab we will create a Canary Route For Blue-green Deployments using the range operator in the helm

1. Create a new Application Deployment files:

   - Create a new folder named  "blue-green" in the root of the repo.

     ```Bash
     mkdir blue-green
     ```

   - Create a Helm Chart in the folder

     ```Bash
     touch blue-green/Chart.yaml
     ```

   - Edit the Chart.yaml with the Following context

   ```YAML
   apiVersion: v2
   name: blue-green
   description: A Helm chart for Kubernetes
   type: application
   version: 1.0.0
   appVersion: "1.0.0"
   ```

   Create values.yaml file:

   ```YAML
   deployment:
     - name: blue
       replicas: 1
       color: blue
       weight: 5
   ```

   - Create a new templates folder in the blue-green folder:

     ```Bash
     mkdir blue-green/templates
     ```

   - Under it create the following files:

    deployment.yaml

     ```YAML
    {{- range .Values.deployment }}
    ---
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      labels:
        app: {{ .name }}
      name: {{ .name }}
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: {{ .name }}
      strategy: {}
      template:
        metadata:
          labels:
            app: {{ .name }}
        spec:
          containers:
          - image: quay.io/rhdevelopers/bgd:1.0.0
            name: {{ .name }}
            env:
            - name: COLOR
              value: {{ .color }}
            resources: {}
            securityContext:
              allowPrivilegeEscalation: false
              capabilities:
                drop:
                - ALL
          securityContext:
            runAsNonRoot: true
            seccompProfile:
              type: RuntimeDefault
    {{- end }}
     ```

    service.yaml file

    ```YAML
    {{- range .Values.deployment }}
    ---
    apiVersion: v1
    kind: Service
    metadata:
      labels:
        app: {{ .name }}
      name: {{ .name }}
    spec:
      ports:
      - port: 8080
        protocol: TCP
        targetPort: 8080
      selector:
        app: {{ .name }}
    {{- end }}
    ```

    route.yaml

    ```YAML
    apiVersion: route.openshift.io/v1
    kind: Route
    metadata:
      labels:
        app: blue-green
      name: blue-green
      annotations:
        haproxy.router.openshift.io/disable_cookies: 'true'
        haproxy.router.openshift.io/balance: 'round-robin'
    spec:
      port:
        targetPort: 8080
      to:
        kind: Service
        name: blue-green
        weight: 0
      alternateBackends:
    {{- range .Values.deployment }}
      - kind: Service
        name: {{ .name }}
        weight: {{ .weight }}
    {{- end }}
    ```

    > Note that the blue-green service has 0 weight so no traffic will be transported to it
    > The route object supports up to 3 Backends services!!

   Add, commit, and push the file to the git repo

     ```bash
     git add.
     git commit -m "create a blue-green chart"
     git push
     ```

2. Create a new argoCD application for the Blue-Green Route

   - In the ArgoCD UI click on "+ New APP" :
   fill the form with these parameters

      - Application Name = blue-green
      - project name = default
      - Sync Policy = Automatic (check the prune & Auto Heal)
      - Repository URL = Your Git Clone URL
      - Revision = main
      - ClusterUrl= '<https://kubernetes.default.svc>'
      - Namespace = user{n}-application

   Click create!

   Wait for the sync to complete and then open the new route URL in the browser

   Refresh several times and see if the web page changes.

3. Change route weights for services.

   - Edit the values.yaml

   Add a new array under deployment

   ```YAML
     - name: green
       replicas: 1
       color: green
       weight: 5
   ```

     ```bash
     git add.
     git commit -m "updated a blue-green route"
     git push
     ```

   Wait for argo to refresh and sync or just sync it manually.

   Now wait for the bubbles you should have blue and green bubbles.

   Add a 3rd color (i.e. "yellow) and see what happens.

   Play with the service weights and see what happens to the bubbles on the page.

## Great Job You have Finished the Bonus Lab
