<div>

<h1 align="center"> DIO-Relartorio </h1>



<h2 align="center"> Para essa jornada que é até que rasuavelmente extensa precisamos pensar como um atacante, ele não sai atacando tudo oque vê pela frente porque apesar de fazer muito barulho, a chance de dar errado é grande. Entretanto nosso ataque deve se performar como um livro, tendo Introdução, Desenvolvimento e Conclusão. </h2>

<h1 align="center"> Início do Ataque ⚔️ </h1>

<p align="center">No começo do ataque começamos pela parte mais básica, indo atrás da identificação daquela maquina e coletando algumas informações. Basta verificar na propria vm com o comando **ip a** este é um comando voltado para OS's linux que retorna informações como o endereço ipv4 da maquina, endereço ipv6 da maquina e enderço MAC da placa de rede.</p>

<p align="center">Após descobrirmos o endereço de ip da maquina, por exemplo: **192.168.0.109** iremos fazer uma checagem para verificar quais serviços estão aceitando conexão, quais não aceitam e até quais podem estar filtrados</p>

<hr>


<p align="center">Entretanto precisaremos de uma ferramenta que quase todos da cybersegurança conhecem chamada **nmap**, com esta ferramenta iremos enumerar serviços, descobrir algumas informações e etc</p>

<summary align="center">Breve resumo sobre o nmap e como usa-lo 🔍:</summary>

<details align="center">nmap é uma ferramenta que cria conexões seja do tipo tcp ou udp ou outras conexões. Para verificar por exemplo se uma porta está ativa no protocolo http ou https ou outro protocolo que faça o uso de conexões tcp ele usa o famoso tripple-way handshake ao seu favor, oque é isso? <br><br> 

É basicamente uma forma que o seu proprio computador (host) usa para se conectar na web.<br>
Sua maquina por exemplo chamada: 192.168.0.108 manda um sinal para o servidor que você quer estabelecer uma conexão com o serviço dele, mandando um sinal chamado **"syn"** e por baixo dos panos este **"syn"** significa **"synchronize"** oque significa no português **"sincronizando ou sincronização"** oque é bem intuitivo, é basicamente uma sincronização que sua host está tentando estabelecer com o servidor, em outras palavras, imagine que você vai na rua fazer compras e se depara com aquele colega seu que já fez faculdade com você, ou algum parente e etc, pra não ser sem educação obviamente kkk quando você se depara com ele irá falar provavelmente **"Eae [nomeDaPessoa], como você tá?"**. <br>
No entanto isso é basicamente uma sincronização com a outra pessoa, você está tentando se conectar  com esta pessoa, e acontece o mesmo entre seu host e o servidor que opera, você (sua maquina) manda um sinal chamado **"syn"** ou seja como se sua maquina tivesse falando para o servidor **"Eae cara beleza?"** e quando aquele servidor esta ativo ele irá te responder com um sinal chamado **"syn-ack"** que é basicamente uma resposta a sua sincronização, imagina o exemplo do parente novamente, quando você fala **"Eae [nomeDaPessoa], como você ta?"** esta pessoa, caso tenha escutado irá responder **"Eae [seuNome], tudo joia?"**, e o mesmo acontece entre sua host e o servidor, você manda um sinal pro servidor, e ele te responde com outro sinal, o **"syn-ack"** que significa **"synchronize-acknowledge"** oque pro português ficaria **"sincronizou-reconheceu" ou "sincronia-reconhecimento"** que significa que o servidor sincronizou uma conexão com sua maquina e reconheceu sua maquina. <br>
Por fim desta conexão com 3-way-handshake acontece um **"acknowledge"** por parte de sua maquina que confirma a conexão e que sua host também reconheceu o servidor.
</details>


<hr>

<p align="center">Agora que já conhecemos o nmap e sabemos o porque e pra que ele funciona vamos rodar alguns comandos basicos para fazer o reconhecimento do nosso alvo, porém pense que o nmap é uma maquina e injetar comandos é apenas girar uma manivela, caso não conheça e não entenda sobre o basico de programação ou redes, irá apenas estar aprendendo a girar uma manivela, e isso o claude faz muito melhor e mais eficiente do que qualquer um, por isso é importante ter uma base consolidada e lógica para quando for jogado a situações especificas conseguir fazer suas proprias ferramentas.</p> <br><br>


<h1 align="center">Comandos basicos para reconhecimento que iremos usar 👨🏽‍💻:</h1>

<p align="center">Primeiro, para saber quais portas estão abertas, os serviços e as versões que operam, utilizaremos o comando: <br><br>

<span align="center">nmap -sV 192.168.0.109</span> <br>
<p>Este comando utiliza o parâmetro **"sV"** que basicamente serve para listar as versões que estão operando naquela determinada host, assim podemos ver versão de OS's, serviços e etc</p>
<br><br>


<p align="center">O resultado será algo como: <br> service ftp/21 open, service http/80 open e diversas outras portas e serviços abertos a conexão, porém oque chama nossa atenção aqui é o serviço ftp, que caso você não tenha conhecimento é o protocolo de transferencia de arquivos, ou seja na mão de um atacante você já imaginou o problema né?</p> <br> <br>


<h1 align="center">Desenvolvimento e utilização do medusa 🐉:</h1>

<p align="center">Agora que já identificamos o serviço ftp aberto, algo gravissimo, vamos ver se conseguimos realmente estabelecer conexão ou se isso pode ser só coincidencia:</p> <br><br>

<p align="center">Utilizamos então o seguinte comando antes de avançar para o medusa:</p> <br><br>

<p align="center">ftp 192.168.0.109</p> <br><br>

<p align="center">Caso o resultado seja:</p> <br>

<p align="center">Connected to 192.168.0.109. <br>
220 (vsFTPd 2.3.4) <br>
Name (192.168.0.109:suamaquina): <br> </p> <br><br>

<p align="center">Encontramos uma forma da mais fajuta de se conectar com a maquina pelo protocolo ftp. <br>
Ok, mas agora precisamos descobrir o usuário e a senha, para isso iramos criar uma wordlist bem comum para aplicações antigas como essa que ainda usam o smb para conexão, não precisaria utilizar wordlists gigantes como a rockyou.txt pois ela é grande demais, poderia levar mais tempo e além disso pode não haver o username ou password la dentro, para isso vamos analisar nosso alvo tentando supor as senhas mais comuns para esse tipo de aplicação</p> <br><br>

<p align="center">Para isso utilizaremos o comando **"echo "msfadmin\nmsadmin\nadmin\nnmsfadmin\npoweradmin\nowneradmin\nmsfadm""** > usuariosComuns.txt</p> <br> 

<p align="center">Esse comando explicado desde o inicio vai basicamente guardar todos esses usuários dentro de um arquivo chamado usuariosComuns.txt, onde **echo** é um comando bem comum para comandos shell linux justamente porque ele atua como um print no python ou printf no c, basicamente para exibir algo na tela. <br> Entre aspas estão os nomes de usuários que quero exibir na tela no caso msfadmin e etc... o "\n" se repetindo é um comando bem comum para a quebra de linha, já que se ele não estivesse neste comando a wordlist ficaria algo como: </p> <br><br>

<p align="center">
msfadminmsadmin <br> 
Logo iria ficar tudo misturado, e como uma senha não pode ser misturada com outra, mesmo que a primeira palavra ou a segunda seja a senha, precisamos de uma quebra de linha pra separar cada palavra.</p> <br> <br>

<p align="center"> Por fim o simbolo ">" seguido com o nome "usuariosComuns.txt" indica para a shell guardar toda a saida do comando anterior dentro de um arquivo chamado usuariosComuns.txt. <br> o Fluxo seria então a exibição de usuarios, e cada usuario exibido ficaria guardado dentro do arquivo "usuariosComuns.txt" assim dando origem a nossa wordlist.</p> <br> <br>

<p align="center">Agora criar uma wordlist para senhas sendo ela:</p> <br> <br>

<p align="center">echo "pass\npasswd\nadmin\nadministrator\nadm\npassword\nadmin123\nmsfadmin > senhasFaceisDeQuebrar.txt
 </p>

<p align="center">Agora com as wordlists criadas vamos usar o medusa para realizar o ataque</p> <br> <br>

<p align="center">Antes de qualquer ataque vamos dar uma breve resumida no que é o medusa: </p> <br> <br>

<p align="center">Medusa é um software usado para a tentativa persistente de senhas em um usuario. Ou seja sua função é encontrar um usuario ativo que seja importante, e testar uma seria de senhas até conseguir entrar nessa conta.</p><br> 

<p align="center">Uma analogia simples seria você tentar encontrar a porta da casa do prefeito da sua cidade, e tentar abrir a fechadura com varias chaves até achar uma que sirva para abrir.</p> <br> <br>


<p align="center">Para isso utilizaremos a seguinte sintaxe e o seguinte comando</p> <br> <br>

<p align="center">medusa -h 192.168.0.109 -U usuariosComuns.txt -P senhasFaceisDeQuebrar.txt -M ftp -t 6</p> <br> <br>

<p align="center">Neste comando o "-h" representa a host no caso o seu alvo que tu quer atacar, o ip nem preciso explicar. <br> "-U" representa o usuario que você vai tentar entrar no caso nos escolhemos uma wordlist para testar varios nomes de usuarios e entrar em suas contas. <br> "-M" indica o Metodo usado  que em nosso caso é o metodo ftp que vamos tentar realizar o bruteforce. <br> "-t 6" indica o tempo que realizaremos o ataque ou seja 6 indica que queremos um teste de senhas mais rapidos, oque em alguns sistemas pode cair no rate limit</p>


<h1 align="center">Conclusão e considerações finais 📋: </h1>

<p align="center">Após realizarmos o ataque de bruteforce, caso dê certo, o medusa irá indicar qual senha e usuario deu certo. Então iremos conseguir entrar com ele por meio do protocolo ftp, em nosso caso na maquina metasploitable2 o usuario admin se chama: msfadmin, e a senha: msfadmin.</br> Então iremos nos conectar por meio do ftp  a esse usuario admin utilizando o comando:<br><br>

<p align="center">ftp 192.168.0.109</p><br>
<p align="center">logo apo colocamos nosso usuario que é msfadmin e o password msfadmin, e então conseguimos acesso ao ftp da aplicação.</p>
<br><br>

<p align="center">Podemos também tentar o ataque de força bruta por meio da web, já ue existe um formulario de login no protocolo http como vimos no nmap um serviço http rodando, e quando entramos, conseguimos achar uma pagina chamada /dvwa/login.php que é basicamente a pagina de login na web desta aplicação, podemos testar também um ataque bruteforce aqui digitando o comando:</p> <br><br>

<p align="center">medusa -h 192.168.0.109 -U usuariosComuns.txt -P senhasFaceisDeQuebrar.txt \ <br>
-m PAGE: '/dvwa/login.php' \ <br>
-m FORM: 'username:^USER^&password=^PASS^&Login=Login' \ <br>
-m 'FAIL=Login Failed' -t 6 <br> <br>

<p align="center">Esse comando vai encontrar a pagina que você indicou que é a pagina /dvwa/login.php, vai encontrar no formulario os campos "username", "password" e "Login" que é o botão de logar-se e vai colocar dentro do campo username aqueles usernames da wordlist um por um, e dentro do campo password aquelas senhas da wordlist uma por uma, e assim vai intercalando uma combinação entre diferentes usuarios e diferentes senhas. <br> Por fim caso o login seja falho o medusa indicará isso na sua saida. Nenhuma magica apenas lógica.</p>


<br><br>

<p align="center"> E agora que conseguimos (se for bem sucedido é claro) o usuario e a senha, podemos logar na aplicação web e pronto, temos acesso...</p>
</p>

<br><br>

<p align="center">Meu muito obrigado por ler essa documentação que escrevi, isso mostrou que aplicações inseguras podem estar em grave risco, e que sempre que possivel devemos evitar deixar protocolos como ftp abertos ou esquecidos pois isso gera uma seria de problemas. Além disso é de extrema importancia que o dono ou admin da aplicação use senhas muito fortes quase impossiveis de serem quebradas, pois caso for uma senha vazada e a aplicação não tiver rate limite basta paciencia e um minimo conhecimento e até uma criança consegue realizar esse tipo de ataque.</p>
</p>






</div>