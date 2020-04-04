### Docker
[Docker best practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)

[Activate Conda Docker](https://pythonspeed.com/articles/activate-conda-dockerfile/)

### Pipeline
[Jenkins](https://code-maven.com/jenkins)

### OpenShift

[Jenkins-CI for Data Science Projects on OpenShift](https://github.com/idealo/jenkins-ci)

[Helmcharts best practices](https://jfrog.com/blog/helm-charts-best-practices/)

[Deploy A Python App to Openshift with Jenkins](https://ruddra.com/posts/openshift-python-gunicorn-nginx-jenkins-pipelines-part-one/)

[How To Remove Docker Images, Containers, and Volumes](https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes)

[How to Create an S2I Builder Image](https://blog.openshift.com/create-s2i-builder-image/)

Minishift with docker

To registry:
oc login -u system:admin <br/>
oc policy add-role-to-user registry-viewer developer <br/>
oc policy add-role-to-user registry-editor developer <br/>
oc get svc -n default  | grep registry <br/>
docker login -u `oc whoami` -p `oc whoami -t` 172.30.1.1:5000 <br/>

s2i build . seldonio/seldon-core-s2i-python3 $(minishift openshift registry)/ds-example/seldon-sklearn-iris <br/>
docker push $(minishift openshift registry)/ds-example/seldon-sklearn-iris  <br/>
oc new-app --image-stream=seldon-sklearn-iris --name=simple-ml-pipeline <br/>
oc expose service simple-ml-pipeline <br/>

https://torstenwalter.de/minishift/openshift/docker/registry/2017/07/25/build-docker-image-and-upload-to-openshift-registry.html <br/>

### Kubernetes

[Setting up with hyperkit driver](https://blog.arkey.fr/2018/06/18/minikube-with-hyperkit/)
<br/>
<br/>kubectl config get-contexts
<br/>minikube start --logtostderr --v=3 --vm-driver=hyperkit
<br/>minikube start --memory 4096
<br/>kubectl cluster-info
<br/>kubectl create deployment test-ml-score-api --image=yevdeveloper/test-ml-score-api:latest
kubectl rollout status deployment test-ml-score-api

# testing without exposing it to the public internet. Used for testing only.
<br/> kubectl port-forward test-ml-score-api-szd4j 5000:5000

## expose a service 
<br/>kubectl expose deployment test-ml-score-api --port 5000 --type=LoadBalancer --name test-ml-score-api-lb
## validate load balancer
<br/> minikube service list
<br/>minikube service test-ml-score-api-lb --url
<br/>curl http://192.168.64.2:30317/score     --request POST     --header "Content-Type: application/json"     --data '{"X": [1, 2]}'

<br/> minikube dashboard
## Clean-up
<br/> kubectl delete deployment test-ml-score-api
<br/> kubectl delete service test-ml-score-api-lb