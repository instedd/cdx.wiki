Note: whoever installs this first please clean up the cut/paste of my history commands below [done at 11pm one night!]

First create an EC2 instance, I used micro, amazon AMI 64 bit, 8G ram. The elasticsearch/mysql will all run on this with the rails code.  Docker containers are used for deployment.

>log into server
<you need a .pem file to access your ec2 instance>
ssh -i "anthony-cdx-dev.pem" ec2-user@54.236.83.163


build EC2  SERVER

 1  pwd

    2  sudo yum update -y 

    3  sudo yum install -y docker

    4  sudo service docker start

    5  sudo usermod -a -G docker ec2-user

    6  docker info

    7  sudo docker info

    8  sudo usermod -a -G docker ec2-user

    9  docker info

   10  logout

   11  docker info

   12  pwd

   13  mkdir apps

   14  cd apps

   15  git clone https://github.com/instedd/cdx.git

   16  sudo yum install git

   17  git clone https://github.com/instedd/cdx.git

   18  ls

   19  cd cdx

   20  cd ..

   21  sudo yum groupinstall "Development Tools"

   22  cd cdx/

   23  make

   24  docker images

   25  docker-compose up -d

   26  pwd

   27  curl -L https://github.com/docker/compose/releases/download/VERSION_NUM/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose

   28  cd ..

   29  curl -L https://github.com/docker/compose/releases/download/VERSION_NUM/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose

   30  curl -L https://github.com/docker/compose/releases/download/VERSION_NUM/docker-compose-`uname install -U docker-compose-s`-`uname -m` > /usr/local/bin/docker-compose

   31  install -U docker-compose

   32  sudo curl -L https://github.com/docker/compose/releases/download/1.4.1/docker-compose-`uname install -U docker-compose-s`-`uname -m` > /usr/local/bin/docker-compose

   33  curl -L https://github.com/docker/compose/releases/download/1.4.1/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose

   34  sudo curl -L https://github.com/docker/compose/releases/download/1.4.1/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose

   35  ls /usr/local/bin/

   36  sudo curl -L https://github.com/docker/compose/releases/download/1.4.1/docker-compose-'uname -s'-'uname -m' > /usr/local/bin/docker-compose

   37  curl -L https://github.com/docker/compose/releases/download/1.4.1/docker-compose-'uname -s'-'uname -m' > /usr/local/bin/docker-compose

   38  sudo mkdir /usr/local/bin/docker-compose

   39  sudo curl -L https://github.com/docker/compose/releases/download/1.4.1/docker-compose-'uname -s'-'uname -m' > /usr/local/bin/docker-compose

   40  sudo rm /usr/local/bin/docker-compose

   41  sudo rm -rf  /usr/local/bin/docker-compose

   42  sudo touch  /usr/local/bin/docker-compose

   43  sudo curl -L https://github.com/docker/compose/releases/download/1.4.1/docker-compose-'uname -s'-'uname -m' > /usr/local/bin/docker-compose

   44  sudo chmod 777 /usr/local/bin/docker-compose

   45  sudo curl -L https://github.com/docker/compose/releases/download/1.4.1/docker-compose-'uname -s'-'uname -m' > /usr/local/bin/docker-compose

   46  docker-compose --version

   47  docker-compose 

   48  sudo rm /usr/local/bin/docker-compose

   49  curl -L https://github.com/docker/compose/releases/download/1.4.1/docker-compose-'uname -s'-'uname -m' > /usr/local/bin/docker-compose

   50  sudo chmod +w /usr/local/bin

   51  curl -L https://github.com/docker/compose/releases/download/1.4.1/docker-compose-'uname -s'-'uname -m' > /usr/local/bin/docker-compose

   52  sudo curl -L https://github.com/docker/compose/releases/download/1.4.1/docker-compose-'uname -s'-'uname -m' > /usr/local/bin/docker-compose

   53  sudo chmod -R 777 /usr/local/bin

   54  sudo curl -L https://github.com/docker/compose/releases/download/1.4.1/docker-compose-'uname -s'-'uname -m' > /usr/local/bin/docker-compose

   55  docker-compose --version

   56  curl -L https://github.com/docker/compose/releases/download/1.4.1/docker-compose-'uname -s'-'uname -m' > /usr/local/bin/docker-compose

   57  docker-compose --version

   58  sudo docker-compose --version

   59  docker-compose --version

   60  chmod -R 777 /usr/local/bin

   61  docker-compose 

   62  curl -L https://github.com/docker/compose/releases/download/1.4.1/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose

   63  chmod +x /usr/local/bin/docker-compose

   64  docker-compose 

   65  docker-compose up -d

   66  pwd

   67  ls

   68  cd cdx

   70  docker images

   71  docker-compose up -d



Make sure your docker-compose.yml contains this, note "80:80"

-cat docker-compose.yml
web:
  build: .
  links:
    - db
    - elasticsearch
    - smtp
    - sshd
  env_file: docker-dev.env
  ports:
    - "80:80"


sudo docker exec -ti cdx_web_1 /bin/bash

rake db:migrate

    2  bundle exec rake db:setup

    3  bundle exec rake db:test:prepare


<exit> to leave shell


>docker-compose stop

>docker-compose up -d


>attach my mysql in docker
docker exec -it cdx_db_1 bash

- mysql –password             #password is blank or root
use cdp;

