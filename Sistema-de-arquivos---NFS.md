
![fundo tectec (1)](https://user-images.githubusercontent.com/70353348/204153968-c7aae01b-3e7d-4202-b8a1-88b8e021b9ca.gif)


# Introdução

Essa wiki documenta todas as etapas de implementação de um sistema de arquivos NFS proposto pelo professor Paulo Henrique Barbosa na disciplina de Sistemas Operacionais do curso de Ciência da Computação do Instituto Federal de Educação, Ciência e Tecnologia do Maranhão - Campus Imperatriz (IFMA). Projeto implementado pelos os discentes do 6º período [Elvis Rodrigues Almeida](https://github.com/Elvis-Almeida) e [Wenderson Oliveira Melo](https://github.com/dswendersonmelo).

### Mas o que é um Sistema de Arquivos NFS?

NFS (Network File System, sistema de arquivos em rede) O NFS é sistema de arquivos distribuídos com um protocolo baseado em RPC, com um relacionamento cliente/servidor entre a máquina que possui um sistema de arquivo a ser distribuído e a máquina que aguarda o acesso a estes sistemas de arquivos, que possibilita ao NAS compartilhar diretórios e arquivos em uma rede. O NFS concede acesso a nível de arquivo a usuários e programas. 

O NFS é útil para compartilhar diretórios de arquivos entre múltiplos usuários da mesma rede. Por exemplo: um grupo de usuários trabalhando no mesmo projeto podem ter acesso aos arquivos deste projeto usando um diretório compartilhado do sistema de arquivo NFS (comumente conhecido como partilha do NFS) montado no diretório /myproject. Para accessar os arquivos compartilhados, o usuário vai ao diretório /myproject. Não há senhas ou comandos especiais para lembrar. Os usuários trabalham como se o diretório estivesse em suas máquinas locais. 

## Como será testado?
O computador que fará o papel de server será o computador do Elvis e o que ficara com o papel do cliente será o do Wenderson.<br>
Testaremos nosso sistema usando um cabo de internet cat5e que alcaça velocidade Gigabit, serão passados arquivos de aproximadamente 15GB 5GB 1GB 100MB 50MB 10MB e 1MB. 

## Especificações dos computadores usados

### Elvis

Processador: Intel® Core™ i5-9300H CPU @ 2.40GHz × 8 <br>
Memória ram: 8GB<br>
Placa de vídeo: GTX 1650<br>
Sistema operacioal: Linux Pop!_OS 22.04 LTS<br>
Disco: SSD NVMe m.2 512GB<br>
Placa de rede: Gigabit

### Wenderson

Processador: Intel i3-1005G1 CPU @ 1.20GHz × 4<br>
Memória ram: 4GB<br>
Sistema operacioal: Ubuntu 22.04.1 LTS<br>
Disco: SSD NVMe 256GB
Placa de rede: Gigabit


# Instalação e Configuração

## No Servidor

### Instalação

1. Digite o comando no seu terminal linux e aperte `Enter`: 
```
sudo apt-get install nfs-kernel-server
```

![Captura de tela de 2022-11-25 18-20-02](https://user-images.githubusercontent.com/70353348/204152244-f05923c5-4ef0-40d8-affc-5e413770dfc1.png)

2. digite `S` e aperte enter novamente:
 
![Captura de tela de 2022-11-25 18-08-13](https://user-images.githubusercontent.com/70353348/204156157-b9f49214-337d-4b8d-aeae-7f252f4d36d9.png)

### Configuração

3. Após finalizado vamos criar um diretório na pasta raiz do sistema operacional. Para chegarmos lá basta digitar o comando `cd ..` até chegar a pasta raiz, estando lá digitaremos esse comando para criar um novo diretório, no nosso caso o diretório se chamarar `fast`:
```
sudo mkdir /nomeDaPasta
``` 
```
sudo mkdir /fast
``` 
![Captura de tela de 2022-11-25 18-24-09](https://user-images.githubusercontent.com/70353348/204157749-d4e5d326-e874-46b4-94b5-50745765ff52.png)

4. Agora vamos listar, para vermos se a pasta foi criada, usando o comando `ls`:

![Captura de tela de 2022-11-25 18-24-23](https://user-images.githubusercontent.com/70353348/204157772-d8ab8599-d9c5-4da9-adbb-882e6d17456a.png)
Podemos ver que nosso diretório foi criado!

5. Nosso próximo passo é entrar no arquivo de configuração de diretórios para adiciornarmos as permissões ao nosso diretório recém criado, Para isso usaremos o seguinte comando:
```
sudo nano /etc/exports 
``` 

![Captura de tela de 2022-11-25 18-24-53](https://user-images.githubusercontent.com/70353348/204157979-6271a2dd-195b-4b0b-98a0-7cd1b779299f.png)

6. Agora nesse janela vamos adicionar as seguintes permissões de leitura, escrita e atualização automática no nosso diretório, Para isso basta adicionar essa linha no final do arquivo dessa maneira:
```
/nomeDaPasta *(rw,sync,no_subtree_check,no_root_squash)
```
```
/fast *(rw,sync,no_subtree_check,no_root_squash)
```
![Captura de tela de 2022-11-25 18-25-07](https://user-images.githubusercontent.com/70353348/204158296-a0d836b0-6dc8-431a-8863-83967e919575.png)

Após digitado aperte `ctrl+x` para finalizar, aperte `S` para salvar e depois `Enter` e `Enter` novamente para sair

7. Seguindo, nessse momento vamos negar todas as permissões de host, para isso vamos entrar no seguinte arquivo que pode ser acessado por esse comando:
```
sudo nano /etc/hosts.deny
```
![Captura de tela de 2022-11-25 18-26-05](https://user-images.githubusercontent.com/70353348/204159880-4e70fa7e-9d12-4886-acf9-db23ae8a3389.png)

8. Com o arquivo aberto você agora vai escrever as seguintes linhas no final do arquivo:
```
portmap: ALL
lockd: ALL
mountd: ALL
rquotad: ALL
```
![Captura de tela de 2022-11-25 18-27-23](https://user-images.githubusercontent.com/70353348/204160013-87467cec-8a3b-4541-862c-f394fcf959b1.png)

Após digitado aperte `ctrl+x` para finalizar, aperte `S` para salvar e depois `Enter` e `Enter` novamente para sair

9. Nessse momento vamos aprovar todas as permissões de host, para isso vamos entrar no seguinte arquivo que pode ser acessado por esse comando:
```
sudo nano /etc/hosts.allow
```
![Captura de tela de 2022-11-25 18-27-50](https://user-images.githubusercontent.com/70353348/204160203-4616b02c-d2f8-48ac-8a3e-5f263bb21198.png)

10. Com o arquivo aberto você agora vai escrever as seguintes linhas no final do arquivo, nesse caso estamos permitindo apenas hosts da rede 192.168.0.0/24:
```
portmap: 192.168.0.0/24
lockd: 192.168.0.0/24
rquotad 192.168.0.0/24
mountd: 192.168.0.0/24
statd: 192.168.0.0/24
```
![Captura de tela de 2022-11-25 18-28-53](https://user-images.githubusercontent.com/70353348/204160320-9be84ca2-74fb-449c-93f5-a5754c463edd.png)

Após digitado aperte `ctrl+x` para finalizar, aperte `S` para salvar e depois `Enter` e `Enter` novamente para sair

11. E para finarlizarmos nossa configuração iremos reinicar nosso servidor, usando o seguinte comando:
```
sudo /etc/init.d/nfs-kernel-server restart
```

![Captura de tela de 2022-11-25 18-29-54](https://user-images.githubusercontent.com/70353348/204160381-40f45ec8-1554-4acb-9c8f-8e2bb5741571.png)

Após reiniciar aparecerá essa mensagem
![Captura de tela de 2022-11-25 18-30-04](https://user-images.githubusercontent.com/70353348/204160549-68beaeb9-e380-4dd6-8ccc-faf786c62903.png)
Dessa forma é para está tudo pronto para uso

## No Cliente

### Instalação

1. Baixe e instale o cliente pelo seguinte comando:

`sudo apt-get install nfs-common`

![install-nfs1](https://user-images.githubusercontent.com/104470835/204919672-d7efce7b-6435-4146-a15d-036a2464ba13.png)
![install-nfs2](https://user-images.githubusercontent.com/104470835/204919702-65e49d8b-c326-403e-ad9f-c06dab8af70c.png)


### Configuração

2. Agora crie um diretório que será montado para o acesso. No meu caso chamei-o de /fast (é interessante ser o mesmo nome usado no servidor para facilitar a nomeação e lembrança dos diretórios), o diretório foi criado como mostra o comando `ls`:

![criaçãode dir](https://user-images.githubusercontent.com/104470835/204920722-fa22a1cd-a74e-417a-aa6e-56a8f568620b.jpg)

3. Abra o arquivo `/etc/fstab` e adicione o link do servidor que no caso é o `IP 192.168.0.1` como mostra a imagem abaixo:
 *  Abrir arquivo
![comando_pasta](https://user-images.githubusercontent.com/104470835/204921181-e40b8302-ba32-4d41-bba5-e84c1b818382.jpg)
 *  Adicionar link do servidor
![link-servidor](https://user-images.githubusercontent.com/104470835/204921842-6c5fe6ba-8059-4f37-9efd-6d74d59bf1bd.jpg)

Perceba que na imagem após o caminho da pasta que criei para ser montada há `nfs rw 0 0`. Os significados são os seguintes: `nfs` - Network System File, `rw` - sistema de arquivos para leitura e escrita, o primeiro `0`- Este campo define se o dump do utilitário de backup fará backup do sistema de arquivos. Se definido como o sistema de arquivos "0" ignorado, o sistema de arquivos "1" será copiado e o segundo `0` - o Fsck order informa ao fsck qual ordem verificar os sistemas de arquivos, se definido como "0" o sistema de arquivos será ignorado. Para saber mais veja [aqui](https://help.ubuntu.com/community/Fstab).

4. Antes de montar definitivamente o diretório `/fast`, configurei o IP da minha placa como `192.168.0.2` para ser da mesma classe de IP do servidor como mostra a imagem abaixo utilizando do comando `ifconfig`:

![modificando a  rede 02](https://user-images.githubusercontent.com/104470835/204922618-9f291ab3-e04e-413b-a386-88f0a6c47f7c.jpg)

5. Agora é montar o diretório com o seguinte comando:

![mount](https://user-images.githubusercontent.com/104470835/204923362-d2546e8a-8d6d-4511-ab42-e822a6fe74bb.jpg)


Pronto, finalmente temos a pasta montada e podemos iniciar os testes!!


# Na Prática
## Conectando 

1. Para conectar com os outros computadores devemos configurar a placa de rede, para o IP da rede. No nosso caso escolhemos configurar os computadores na rede 192.168.0.0/24, assim o computador do Elvis que será o servidor ficou com o IP 192.168.0.1 e o computador do Wenderson que será o cliente ficou com o IP 192.168.0.2. Mas para setar o IP do computador faremos o seguinte, primeiro digite esse código no seu terminal e aperte `Enter`:

```
ifconfig
```
![Captura de tela de 2022-11-25 18-33-38](https://user-images.githubusercontent.com/70353348/204898688-6f411d4d-7e2c-496b-9785-b816c971b9bb.png)

2. Veja que esse comando mostra muita muita informação mas para continuarmos usaremos por agora só o nome da placa de rede cabeada que nesse caso é `Nome da placa`. usaremos essa informação para o próximo comando, que é de fato para setar o IP, que é o seguinte:
```
ifconfig eth0 192.168.0.1
```




## Testes
 

