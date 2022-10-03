docker load --input images.tar

docker-compose up --no-build --remove-orphans --force-recreate

To connect another server using file explorer.

\\hvsrv2019-2.asidatamyte.com\c$

To clean everything then we can use below command.

PS C:\DigitalClipboard> docker system prune -a
WARNING! This will remove:
  - all stopped containers
  - all networks not used by at least one container
  - all images without at least one container associated to them
  - all build cache

Are you sure you want to continue? [y/N] y
Deleted Containers:


DOCKER_CLIENT_TIMEOUT=120
COMPOSE_HTTP_TIMEOUT=120

Error we are getting,

PS C:\dc-build> docker-compose up --no-build --remove-orphans --force-recreate
WARNING: The SEND_ERROR_EMAIL variable is not set. Defaulting to a blank string.
WARNING: The USE_SETTINGS_FOR_FORGOT_PASSWORD variable is not set. Defaulting to a blank string.
WARNING: The LOG_APP_SYNC_RESPONSE variable is not set. Defaulting to a blank string.
Creating network "dc-build_digitalclipboard" with the default driver
Creating redis ... done
Creating solr   ... error
Creating ishout ...

Creating ishout ... done

ERROR: for solr  Cannot start service solr: hcsshim::CreateComputeSystem 6b6a43efb0f749af10a5d073a5e803ea9054b5e71ee449680eec65c58c5f87d8: This operation returned because the timeout period expired.
ERROR: Encountered errors while bringing up the project.
PS C:\dc-build> dir

