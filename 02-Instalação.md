A priori a primeira parte sera a instalacao do server
Estou utilizando o Ubuntu Server 20.04
01-Entao Instalar o Ubuntu Server
02-Atualize seu sistema (mantenha os arquivos de configuração locais, se solicitado) e reinicie:

**sudo apt update**
**sudo apt dist-upgrade -y && sudo reboot**

**instale fail2ban:**

o Fail2Ban - é uma ferramenta automatizada para impedir tentativas de acesso indevido, o processo é o seguinte, houve varias tentativas sem sucesso ele automaticamente bloqueia o ip da conexao inserindo como tentativa negada e com entrada nao autorizada no firewall.

**sudo apt install -y fail2ban**

Posteriormente, você configurará o Fail2Ban para funcionar com Prosódia (consulte “Fail2Ban para Prosódia” em instruções de autenticação ).

Neste momento iremos definir e habilitar firewall (UFW):

**sudo apt install -y ufw**

**sudo ufw allow OpenSSH**

**sudo ufw allow http**

**sudo ufw allow https**

**sudo ufw allow in 10000:20000/udp**

**sudo ufw allow 5222/tcp**

**sudo ufw allow 5269/tcp**

**sudo ufw enable**





