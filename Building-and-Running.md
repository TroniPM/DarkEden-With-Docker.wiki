You can download the GIT repository from here https://github.com/TroniPM/DarkEden-With-Docker, or just:
```sh
git clone https://github.com/TroniPM/DarkEden-With-Docker
```

Install the docker:
```sh
$ apt install docker.io
```

After downloaded, get inside the folder:
```sh
cd DarkEden-With-Docker/
```

After, build the image giving your name (i used 'dk'):
```sh
$ docker build -t dk . 
```

**After, you can create the container (remember change to your name). This command will open the ports in HOST SO randomly. If you run this command, you will have to change the client conf ports to match the new ports:
```sh
CONTAINER=`sudo docker run -d -P -e "MYSQL_ROOT_PASSWORD=123" dk`
```
**You can do this to open the ports on HOST and GUEST statically:
```sh
CONTAINER=`sudo docker run -d  -p 9999:9999/tcp -p 9999:9999/udp -p 9998:9998/tcp -p 9998:9998/udp -p 9997:9997/tcp -p 9997:9997/udp -p 9996:9996/tcp -p 9996:9996/udp -p 9977:9977/tcp -p 9977:9977/udp -p 9900:9900/tcp -p 9900:9900/udp -p 9876:9876/tcp -p 9876:9876/udp -p 9800:9800/tcp -p 9800:9800/udp -p 5001:5001/tcp -p 5001:5001/udp -p 5000:5000/tcp -p 5000:5000/udp -p 3306:3306/tcp -p 3306:3306/udp -p 3001:3001/tcp -p 3001:3001/udp -p 2999:2999/tcp -p 2999:2999/udp -p 1111:1111/tcp -p 1111:1111/udp -e "MYSQL_ROOT_PASSWORD=123" dk`
```

Now, just open your container:
```sh
$ docker exec -it ${CONTAINER} /bin/bash
```

Inside your container, run the setup bash file located in /. Remember to enter a host public ip address, or your players won't be able to access the server:
```sh
./setup.sh xxx.xxx.xxx.xxx
```

Now, you are good to go. Just start the server:
```sh
./start
```

Yeah, simple like that.