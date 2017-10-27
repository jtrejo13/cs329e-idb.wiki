# Namecheap
We used Namecheap (www.namecheap.com) to obtain our domain name (nettunes.me).  They provide free .me domains to university students for one year at https://nc.me/.  It’s as easy as typing in a domain name and setting up an account. We then connected this domain name to our GCP project.

# GCP Server
We used GCP (Google Cloud Platform) to deploy our website. First, we created a GCP project for App Engine. App Engine offers abstracted computing power, which allows us to focus on the code and not the infrastructure. We included a .yaml to configure the server. After testing our app in the local GCP environment, we deployed it with the simple command `gcloud app deploy` from the directory also containing the .yaml file. 