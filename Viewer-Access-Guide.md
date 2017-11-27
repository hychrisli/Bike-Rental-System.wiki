This project is deployed on GKE without external IPs. Users need to user kubectl port-forward to view the UI. The setup steps are as follows: 
* Install [gcloud SDK](https://cloud.google.com/sdk/downloads) (skip if already installed)
* Install Kubectl (skip if already installed)
```bash 
gcloud components install kubectl
```  
* Login as the proper user 
```bash 
gcloud auth login <username> 
```
* Connect to the cluster
```bash 
gcloud container clusters get-credentials brs-cluster --zone us-west1-c --project bike-rental-system 
```
* Port forward from local to GKE pods
```bash 
kubectl port-forward station-rest 8080:8080 
```