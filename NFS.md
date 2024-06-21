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
![06](https://github.com/JRMadara/NFS/assets/113131981/c6e4a0b5-239b-40bb-9295-8f57a50de33a)
***
#### Configuração das Permissões

Primeiro use o comando "nano /etc/hosts.deny", para acessar o arquivo "hosts.deny", depois adicione, no arquivo, as seguintes linhas:

portmap: ALL
lockd: ALL
mountd: ALL
rquotad: ALL

dessa forma, vamos negar tudo para depois liberar.
***
![07](https://github.com/JRMadara/NFS/assets/113131981/d41f1e33-0202-473c-815f-476da38843f1)
***
![08](https://github.com/JRMadara/NFS/assets/113131981/0f10dc57-7d5d-491c-9fb9-83313fd087d0)
***
![09](https://github.com/JRMadara/NFS/assets/113131981/5ac4d38d-8770-42c0-abaf-bf23eac208d7)
***
Vamos acessar o arquivo 'hosts.allow' com o comando "nano /etc/hosts.allow".
***
![10](https://github.com/JRMadara/NFS/assets/113131981/bf3659e7-747a-414b-a07d-7a689b2ad703)
***
![11](https://github.com/JRMadara/NFS/assets/113131981/87fee805-5918-46e4-a245-1b1af5ad596b)
***
Seguindo, vamos liberar o acesso a hosts específicos adicionando as seguintes linhas de acordo com a rede em questão:

portmap: 10.0.0.0/24

lockd: 10.0.0.0/24

rquotad 10.0.0.0/24

mountd: 10.0.0.0/24

statd: 10.0.0.0/24

***
![12](https://github.com/JRMadara/NFS/assets/113131981/6768dae2-d810-49ca-982f-1dbec7d8f5e6)
***
Agora vamos reiniciar o serviço NFS com o comando "sudo /etc/init.d/nfs-kernel-server restart".
***
![13](https://github.com/JRMadara/NFS/assets/113131981/45299d02-b3b8-456e-8f87-a518b64d8fe9)
***
![14](https://github.com/JRMadara/NFS/assets/113131981/51dc21e7-fc89-402e-ad81-003719c8c9a6)
***

***
### Cliente

***
#### Instalação e Configurações

Instale o cliente com o comando "sudo apt-get install nfs-common".
***
![15](https://github.com/JRMadara/NFS/assets/113131981/e48b7f8d-9940-4be2-920f-a28e5d366a17)
***
![16](https://github.com/JRMadara/NFS/assets/113131981/bcb254f9-dfdf-43b2-8b12-809d96ead450)
***
Crie a pasta para o acesso usando o comando "sudo mkdir /media/intranet"
***
![17](https://github.com/JRMadara/NFS/assets/113131981/f300079d-c160-4014-9813-07f807f1bdd1)
***
Abrar arquivo "fstab" com o comando "nano /etc/fstab".
***
![18](https://github.com/JRMadara/NFS/assets/113131981/360f9c90-1772-41d4-bb55-9ba2057b2386)
***
![19](https://github.com/JRMadara/NFS/assets/113131981/6216a5ba-a5a2-4e61-ae72-efbbedb3c68e)
***
Adicione o link do servidor utilizando o comando "_ip_servidor_:/intranet /media/intranet nfs rw 0 0".
***
![20](https://github.com/JRMadara/NFS/assets/113131981/3202519d-50c0-4d46-afa0-099abbe3156f)
***
Montar o diretório com o comando "sudo mount _ip_servidor_:/intranet /media/intranet".
***
![21](https://github.com/JRMadara/NFS/assets/113131981/63267191-be57-47d9-ad87-a3028a4d7f7c)

