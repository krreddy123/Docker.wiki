## How to pull docker images from azure container registry## 

First, we need to enable access keys by going to Azure container registry --> access keys --> enable admin user

docker login mycontainerregistry99402.azurecr.io --username mycontainerregistry99402 --password "/dp9gCT2P10eFU6Ddu+NsF47g7hjU1hD"

docker save busybox > busybox.tar