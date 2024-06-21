***
### Servidor

***
#### Instalação e Configurações Iniciais

Use o comando "sudo apt-get install nfs-kernel-server" para instalar o servidor.

Crie a pasta que será compartilhada com o comando "mkdir /intranet".

Abra o arquivo exports com o comando "nano /etc/exports".

Adicione a pasta criada no final do arquivo e dê as permissões de leitura e escrita a atualização automática com o comando "/intranet *(rw,sync,no_subtree_check,no_root_squash)".

***
#### Configuração das Permissões

Primeiro use o comando "nano /etc/hosts.deny", para acessar o arquivo "hosts.deny", depois adicione, no arquivo, as seguintes linhas:

portmap: ALL
lockd: ALL
mountd: ALL
rquotad: ALL

dessa forma, vamos negar tudo para depois liberar.

Vamos liberar o acesso a hosts específicos com o comando "nano /etc/hosts.allow".

Seguindo, vamos liberar o acesso a hosts específicos adicionando as seguintes linhas de acordo com a rede em questão:

portmap: 10.0.0.0/24
lockd: 10.0.0.0/24
rquotad 10.0.0.0/24
mountd: 10.0.0.0/24
statd: 10.0.0.0/24

Agora vamos reiniciar o serviço NFS com o comando "sudo /etc/init.d/nfs-kernel-server restart".


***
### Cliente

***
#### Instalação e Configurações

Instale o cliente com o comando "sudo apt-get install nfs-common".

Crie a pasta para o acesso usando o comando "sudo mkdir /media/intranet"

Abrar arquivo "fstab" com o comando "nano /etc/fstab".

Adicione o link do servidor utilizando o comando "_ip_servidor_:/intranet /media/intranet nfs rw 0 0".


Montar o diretório com o comando "sudo mount _ip_servidor_:/intranet /media/intranet".

