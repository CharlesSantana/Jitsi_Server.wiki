**Esta é somente uma sugestão de como podemos implementar um serviço MEETING e de como ele pode ser propositalmente legal para ter suas proprias vide conferencias, com base na experiencia de alguns autores, este é um case para um sucesso de instalação.**

## Requisitos do servidor

### Servidor:
**Deve funcionar em 1 núcleo, 1 GB de RAM - sugerido (pelo menos) 2 núcleos, 2 GB de RAM (escala de acordo com suas necessidades)**

### SO
**Debian 10 minimal (apenas sshd e utilitários do sistema básico) - ubuntu 18.04**
### Nome do host

**Meet.example.com(altere para o domínio real que você está usando)**
### Registro DNS

**Criar registros DNS A para meet.example.com.**

### NOTA: você não precisa criar um registro DNS para auth.meet.example.com. É apenas um domínio interno usado pelo jicofo para se conectar à prosódia .
