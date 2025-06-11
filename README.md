# création projet gcloud cli
gcloud config set project oc-project7-app

# vérification projets existants
gcloud config get-value project

# login gcloud
gcloud auth login



# set gcp project
gcloud config set project oc-p7-app-gcp

# check current project 
gcloud config get-value project

# list cloud run services 
gcloud run services list --platform managed

# change authorizations on projets
gcloud beta run services add-iam-policy-binding --region=europe-west9 --member=allUsers --role=roles/run.invoker user-api
gcloud beta run services add-iam-policy-binding --region=europe-west9 --member=allUsers --role=roles/run.invoker streamlit-app


