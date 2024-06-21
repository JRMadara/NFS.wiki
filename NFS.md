***
### Servidor

***
#### Instalação e Configurações Iniciais
***
Use o comando "sudo apt-get install nfs-kernel-server" para instalar o servidor.
***
![01](https://github.com/JRMadara/NFS/assets/113131981/399a4929-cab0-45a2-8c96-1cb3203c610c)
***
![02](https://github.com/JRMadara/NFS/assets/113131981/a2389a04-c897-4de0-8997-8d3d58653808)
***
Crie a pasta que será compartilhada com o comando "mkdir /intranet".
***
![03](https://github.com/JRMadara/NFS/assets/113131981/ab631f01-a4f8-41f5-9b31-31d936f09c36)
***
Abra o arquivo 'exports' com o comando "nano /etc/exports".
***
![04](https://github.com/JRMadara/NFS/assets/113131981/fa20b36f-0afd-44d0-a4ab-bef9fa4338df)
***
![05](https://github.com/JRMadara/NFS/assets/113131981/d84d9f7d-5588-4a9a-bb54-9677c46bd53a)
***
Adicione a pasta criada no final do arquivo e dê as permissões de leitura e escrita a atualização automática com a instrução "/intranet *(rw,sync,no_subtree_check,no_root_squash)".
***
![06](https://github.com/JRMadara/NFS/assets/113131981/8559021e-f995-4b7a-ae01-73775ea9738f)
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

