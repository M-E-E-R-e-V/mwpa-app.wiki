Welcome to the mwpa-app wiki!

# for Admins:


# for Devs:

With these steps you can test your current developer version on your system. I created this scenario so that I can test/develop the mobile app. For this I started a container in a Proxmox and imported my image with Docker.

## 1. Create Docker Image
After the git clone of the repository, start the docker-compose file that is carried along. This will build the image for MWPA on your own computer:

`docker compose up`

## 2. Upload image to dev-machine
## 3. Install with 'docker compose'