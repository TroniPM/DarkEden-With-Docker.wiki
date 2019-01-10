# Welcome to the DarkEden-With-Docker wiki!

# FAQ
1. What is Docker?
* Please, google it.

2. Why darkeden v2?
* I just like it.

3. Why Docker instead own Ubuntu?
* Darkeden is an old game, with old libs, old database, with very very known bugs, besides the server is only found compiled (maybe with backdoors too, who konws...). To avoid these kind of problems, Docker get in scene. It'll keep away the HOST SO (your machine/vps) from GUEST SO (dk server), adding here a protection layer.

4. Why mysql4?
* Eu só consegui fazer nessa versão (4.1.x). Na versão atual do mysql (5.7) aparece um erro de "bad handshaking" ao executar o servidor, provavelmente por causa dos protocolos de comunicação. Futuramente, se isso for resolvido, passaremos a utilizar a versão 5.7.x ou mais atual.

5. Why docker i386/ubuntu image?
* The libstdc is for i386 architecture. You can try convert it to amd64 and try with amd64/ubuntu instead.

6. Why is not possible change database names (DARKEDEN and USERINFO)?
* Some softon (i guess) super smart guy/woman hard coded, somewhere in 'ClientManager Initialization', the database name instead read from conf file. How i found out? Mysql sniffing.