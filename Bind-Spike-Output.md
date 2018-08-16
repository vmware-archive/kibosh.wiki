### Possible bind implementation
* During provision call, the Helm chart is deployed
  - Create service instance (pods) &
  - Secrets are created in given namespace (For example: mysql root password.)
* During bind call 2 jobs are run. 
  - Job 1
     - Run on service author provided image with secrets created during provision mounted
     - Writes the desired response to `/data/bind-response/response.json`
  - Job 2
     - Runs on our image & mounts the same volume
     - Reads bind-response
     - Calls the k8s API to create a secrete from the bind response
  - Job 2 is needed so that we can get this data back out into the Kibosh broker
* The example below, job 1 is producer and job 2 is consumer

#### Assumptions
* ISV isn't willing to invest in a lot of custom code for bind

#### Disadvantages of this approach
* It's a crazy rube-golderberg machine
* We have to ship and maintain an image to do job 2

#### Advantages
* Minimal work on service author side to implement (could just be a docker file with a commands)
* We do a chunk of the work (dealing with k8s)
* No complicated operator, can do it in just a bit o' shell

#### Scratch code

job_role.yml:
```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: job-sa
  namespace: default
---
apiVersion: rbac.authorization.k8s.io/v1beta1
kind: ClusterRoleBinding
metadata:
  name: job-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
  - kind: ServiceAccount
    name: job-sa
    namespace: default
```

job_test.yml:
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: test
spec:
  template:
    spec:
      serviceAccountName: job-sa
      automountServiceAccountToken: true
      volumes:
      - name: bind-storage
        emptyDir: {}
      - name: mysql
        secret:
          secretName: guilded-ostrich-mysql
      containers:
      - name: producer
        image: cfplatformeng/debug
        volumeMounts:
        - name: mysql
          mountPath: /data/mysql
        - name: bind-storage
          mountPath: /data/bind-response
        command: ["/bin/sh"]
        args:
          - "-c"
          - |
            ls /data/mysql
            cp /data/mysql/mysql-root-password /data/bind-response/response.json
      - name: consumer
        image: cfplatformeng/debug
        volumeMounts:
        - name: bind-storage
          mountPath: /data/bind-response
        command: ["/bin/sh"]
        args:
          - "-c"
          - |
            echo "token"
            export kube_token=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
            export bind_response=$(cat /data/bind-response/response.json | base64 )
            echo ${bind_response}
            echo ${kube_token}
            curl -k \
                -X POST \
                -d @- \
                -H "Authorization: Bearer $kube_token" \
                -H 'Accept: application/json' \
                -H 'Content-Type: application/json' \
                https://$KUBERNETES_SERVICE_HOST:$KUBERNETES_PORT_443_TCP_PORT/api/v1/namespaces/default/secrets <<EOF
            {
              "kind": "Secret",
              "apiVersion": "v1",
              "metadata": {
                "name": "test-foo"
              },
              "type": "Opaque",
              "data": {
                "response": "$bind_response"
              }
            }
            EOF
      restartPolicy: Never
  backoffLimit: 4
```