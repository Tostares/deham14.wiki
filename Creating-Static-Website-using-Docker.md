sudo yum update -y

sudo yum install docker -y

sudo systemctl enable docker

sudo service docker start

sudo usermod -a -G docker ec2-user

sudo systemctl status docker

sudo yum install git

https://github.com/designmodo/html-website-templates.git

sudo nano Dockerfile


```bash
sudo yum update -y

sudo yum install docker -y

sudo systemctl enable docker

sudo service docker start

sudo usermod -a -G docker ec2-user

sudo systemctl status docker

sudo yum install git

git clone https://github.com/designmodo/html-website-templates.git

sudo nano Dockerfile


FROM nginx:alpine

COPY . /usr/share/nginx/html/

sudo docker build -t mywebsite .

sudo docker run -d -p 8080:80 mywebsite