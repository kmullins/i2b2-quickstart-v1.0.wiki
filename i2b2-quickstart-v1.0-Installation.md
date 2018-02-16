Welcome to the i2b2-quickstart-v1.0 wiki!

The i2b2-quickstart-v1.0 build will build i2b2 on a local VM or on an AWS instance. The build has been verified on a 64bit Centos 7 instance using http, wildfly 10, and postgresql.

Here are the install instructions:

1)  Before login to VM or AWS instance, verify that the following ports are open and available:
    Ports 80, 8080, 9090, 5432, 22

2) ssh to AWS instance

3) sudo su - && cd /opt

4) export IP_

5)  export IP_ADDRESS=[external IP ADDRESS or hostname]
                  example : export IP_ADDRESS=54.235.234.152

6)  git clone -b i2b2-Branch-v1.1 --single-branch https://github.com/kmullins/i2b2-quickstart-v1.0.git

7)  cd i2b2-quickstart
                git status  ### Verify that you are using branch i2b2-Branch-v1.1

8)  sudo sh scripts/install/centos_first_install.sh $IP_ADDRESS 2>&1|tee first.log

9)  To verify installation see: http://[ipaddress]/webclient/







