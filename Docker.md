# docker asennus linux mint 21

Asennus ohjeet: [computingforgeeks](https://computingforgeeks.com/install-docker-docker-compose-on-linux-mint/?utm_content=cmp-true)
```
sudo apt update
sudo apt -y install apt-transport-https ca-certificates curl software-properties-common
sudo apt -y remove docker docker-engine docker.io containerd runc

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu jammy stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

cat /etc/apt/sources.list.d/docker.list
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin
 # luodaan käyttäjä ja ryhmä
sudo usermod -aG docker $USER
newgrp docker
 # tarkistetaan docker versio
docker version
 # Testataan dockkerin kontit
docker run --rm -it  --name test alpine:latest /bin/sh
cat /etc/os-release
exit
```