# Welcome to the DarkEden-With-Docker wiki!

To see how to build and run this beauty, go to [Building and Running](https://github.com/TroniPM/DarkEden-With-Docker/wiki/Building-and-Running) page.

# FAQ
1. What is Docker?
* Please, google it. BUT... Docker is based on the idea of that you can package your code with dependencies into a deployable unit called a container. For a visual explanation, think of the shipping containers used for intermodal shipping. You put your package (code and dependencies) in the container, ship it using a boat or train (laptop or cloud) and when it arrives at its destination it works (runs) just like it did when it was shipped. Docker creates an isolated Linux process using software fences. The other part of the puzzle are images. Images are an artifact, essentially a snapshot of the contents a container is meant to run. Low overhead: Unlike virtual machine hypervisors, Docker is lightweight and very fast, containers are small and boot instantly. [Gerry Fleming](https://www.nebulaworks.com/blog/2015/03/24/what-is-docker-a-simple-explanation/), 2015.

2. Why darkeden v2?
* I just like it.

3. Why Docker instead own Ubuntu?
* Darkeden is an old game, with old libs, old database, with very very known bugs, besides the server is only found compiled (maybe with backdoors too, who konws...). To avoid these kind of problems, Docker get in scene. It'll keep away the HOST SO (your machine/vps) from GUEST SO (dk server), adding here a protection layer.

4. Why mysql4?
* I just managed to make it work with version (4.1.x). On mysql current version (5.7.x), while starts dk server, gives an error "bad handshaking", probably beacuse protocols mismatch. In the future, if we can get this working on lastest mysql version, we'll migrate.

5. Why docker i386/ubuntu image?
* The libstdc is for i386 architecture. You can try convert it to amd64 and try with amd64/ubuntu instead.

6. Why is not possible change database names (DARKEDEN and USERINFO)?
* Some softon (i guess) super smart guy/woman hard coded, somewhere in 'ClientManager Initialization', the database name instead read from conf file. How i found out? Mysql sniffing.