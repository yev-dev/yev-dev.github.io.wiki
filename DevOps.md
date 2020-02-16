[Jenkins](https://code-maven.com/jenkins)

[Jenkins-CI for Data Science Projects on OpenShift](https://github.com/idealo/jenkins-ci)

[Deploy A Python App to Openshift with Jenkins](https://ruddra.com/posts/openshift-python-gunicorn-nginx-jenkins-pipelines-part-one/)

Minishift with docker

To registry:
oc login -u system:admin </br>
oc policy add-role-to-user registry-viewer developer </br>
oc policy add-role-to-user registry-editor developer</br>
oc get svc -n default  | grep registry </br>
docker login -u `oc whoami` -p `oc whoami -t` 172.30.1.1:5000 </br>

https://torstenwalter.de/minishift/openshift/docker/registry/2017/07/25/build-docker-image-and-upload-to-openshift-registry.html