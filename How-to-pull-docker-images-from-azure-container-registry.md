## How to pull docker images from azure container registry## 

First, we need to enable access keys by going to Azure container registry --> access keys --> enable admin user

docker login digitalclipboardregistry.azurecr.io --username DigitalClipboardRegistry --password "onMxgWb9DlMeMgIgHs81/wUYfJcq4B8m"

Then pull the images by using below command.

docker pull digitalclipboardregistry.azurecr.io/digitalclipboard/ishout:latest

docker save busybox > busybox.tar