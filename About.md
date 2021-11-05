# Use
The main use of this API is to write images to a shared Google Drive from Raspberry Pis deployed in the field. 

# Stack
The API is made with [Plumber](https://www.rplumber.io), an R package that converts R code into an API. Red Hat's OpenShift platform is used to create and host a Docker container made from the R code and Dockerfile within this GitHub repo. 

The R package {[googledrive](https://googledrive.tidyverse.org)} is used to interact with the Drive API.

# Docs
📚 View the Docs [here](https://photos-sunnydayflood.apps.cloudapps.unc.edu/__docs__/)