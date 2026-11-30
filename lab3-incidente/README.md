Laboratório Avaliativo 3 — Investigação de Incidente Linux

Curso: Reskilling
Módulo: Linux e Cibersegurança
Laboratório: Sessão 7 — Mini-CTF
Formador: Péricles Borges
Data: 20 de novembro de 2026

1. Resumo Executivo

[Escrever quatro ou cinco frases explicando o que aconteceu, quais foram os riscos identificados e quais as medidas recomendadas.]

2. Provas da Investigação
Tarefa 2 — Reconhecimento da máquina
Pergunta
Qual domínio do servidor de tempo a VM entrou em contato para sincronizar seu horário?
Comando: 

Resultado:

ntp.ubuntu.com


Leitura:
[Explicar o significado do resultado.]

Livro: [Ficheiro de registo]
Hora: [Hora, se disponível]
2.
## 2.1. Que domínio de servidor de hora é que a VM contactou para sincronizar a sua hora?

**Comando utilizado**
ls -la |
grep -iE "timesync|ntp|chrony|clock" /var/log/syslog
*Resultado**
ntp.ubuntu.com

**Ficheiro**

2026-11-30T00:13:28.239929+00:00 thm-vm systemd-timesyncd[261]: Timed out waiting for reply from 91.189.91.157:123 (ntp.ubuntu.com).
2026-11-30T00:13:38.490008+00:00 thm-vm systemd-timesyncd[261]: Timed out waiting for reply from 185.125.190.56:123 (nt.ubuntu.com).
2026-11-30T00:13:48.739984+00:00 thm-vm systemd-timesyncd[261]: Timed out waiting for reply from 185.125.190.57:123 (nt.ubuntu.com).
2026-11-30T00:13:58.990251+00:00 thm-vm systemd-timesyncd[261]: Timed out waiting for reply from 185.125.190.58:123 (nt.ubuntu.com).
2026-11-30T00:14:41.489979+00:00 thm-vm systemd-timesyncd[261]: Timed out waiting for reply from 91.189.91.157:123 (ntp.ubuntu.com).
2026-11-30T00:14:51.740322+00:00 thm-vm systemd-timesyncd[261]: Timed out waiting for reply from 185.125.190.56:123 (nt.ubuntu.com).
2026-11-30T00:15:01.989969+00:00 thm-vm systemd-timesyncd[261]: Timed out waiting for reply from 185.125.190.57:123 (nt.ubuntu.com).
2026-11-30T00:15:12.239968+00:00 thm-vm systemd-timesyncd[261]: Timed out waiting for reply from 185.125.190.58:123 (nt.ubuntu.com).
2026-11-30T00:16:26.740016+00:00 thm-vm systemd-timesyncd[261]: Timed out waiting 

2.2. Qual é a mensagem do kernel proveniente do Yama em /var/log/syslog?
grep -i "yama" /var/log/syslog

Resultado:
becoming mindful

Leitura:
[Explicação.]
2025-08-13T13:41:48.176648+00:00 thm-vm kernel: LSM: initializing lsm=lockdown,capability,landlock,yama,apparmor,ima,evm
2025-08-13T13:41:48.176653+00:00 thm-vm kernel: Yama: becoming mindful.
2025-08-13T13:57:19.908951+00:00 thm-vm kernel: LSM: initializing lsm=lockdown,capability,landlock,yama,apparmor,ima,evm
2025-08-13T13:57:19.908956+00:00 thm-vm kernel: Yama: becoming mindful.
2025-08-28T14:02:07.691518+00:00 thm-vm kernel: LSM: initializing lsm=lockdown,capability,landlock,yama,apparmor,ima,evm
2025-08-28T14:02:07.691523+00:00 thm-vm kernel: Yama: becoming mindful.
2025-09-09T13:45:41.659295+00:00 thm-vm kernel: LSM: initializing lsm=lockdown,capability,landlock,yama,apparmor,ima,evm
2025-09-09T13:45:41.659300+00:00 thm-vm kernel: Yama: becoming mindful.
2026-11-29T14:59:09.631467+00:00 thm-vm kernel: LSM: initializing lsm=lockdown,capability,landlock,yama,apparmor,ima,evm
2026-11-29T14:59:09.631472+00:00 thm-vm kernel: Yama: becoming mindful.
## 2.3. Linha temporal dos eventos
13/08/2025	13:41:48	O kernel iniciou os módulos de segurança LSM (Linux Security Modules), incluindo AppArmor, Yama, Landlock e outros mecanismos de proteção.
13/08/2025	13:41:48	O mecanismo de segurança Yama foi inicializado, conforme indicado pela mensagem Yama: becoming mindful.
13/08/2025	13:57:19	O kernel voltou a registar a inicialização dos módulos de segurança LSM.
13/08/2025	13:57:19	O mecanismo de segurança Yama foi novamente inicializado.
28/08/2025	14:02:07	O kernel registou a inicialização dos módulos de segurança LSM.
28/08/2025	14:02:07	O mecanismo de segurança Yama foi inicializado.
09/09/2025	13:45:41	O kernel registou novamente a inicialização dos módulos de segurança LSM.
09/09/2025	13:45:41	O mecanismo de segurança Yama foi inicializado.
30/11/2026	00:13:23	O kernel iniciou os módulos de segurança LSM, incluindo lockdown, capability, landlock, Yama, AppArmor, IMA e EVM.
30/11/2026	00:13:23	O mecanismo de segurança Yama foi inicializado.
Data	Hora (UTC)	Evento identificado
30/11/2026	00:13:28	O serviço systemd-timesyncd registou um tempo de espera esgotado na tentativa de comunicação com o servidor NTP 91.189.91.157:123.
30/11/2026	00:13:38	Falha de resposta do servidor NTP 185.125.190.56:123.
30/11/2026	00:13:48	Falha de resposta do servidor NTP 185.125.190.57:123.
30/11/2026	00:13:58	Falha de resposta do servidor NTP 185.125.190.58:123.
30/11/2026	00:14:41	Nova tentativa de comunicação com 91.189.91.157:123, sem resposta.
30/11/2026	00:14:51	Nova falha de comunicação com 185.125.190.56:123.
30/11/2026	00:15:01	Nova falha de comunicação com 185.125.190.57:123.
30/11/2026	00:15:12	Nova falha de comunicação com 185.125.190.58:123.
30/11/2026	00:16:26	Nova tentativa sem sucesso de comunicação com 185.125.190.56:123.
30/11/2026	00:16:36	Nova tentativa sem sucesso de comunicação com 91.189.91.157:123.
30/11/2026	00:16:47	Nova falha de comunicação com 185.125.190.58:123.
30/11/2026	00:16:57	Nova falha de comunicação com 185.125.190.57:123.


3. — Investigação do ataque
    3.1. Que endereço IP falhou o início de sessão em vários utilizadores via SSH?
Pergunta 1

Comando:
sudo grep "Failed password" /var/log/
grep "sshd.*Failed password" /var/log/auth.log | awk 
'{for(i=1;i<=NF;i++){if($i=="for")user=$(i+1);if($i=="from")ip=$(i+1)} print ip, user}' | sort | uniq -c | sort -nr

Resultado:

10.14.94.82

[Explicação.]

ubuntu@thm-vm:~$ grep "sshd.*Failed password" /var/log/auth.log
2025-08-13T15:56:18.903048+00:00 thm-vm sshd[1176]: Failed password for root from 10.14.94.82 port 57696 ssh2
2025-08-13T15:56:31.754409+00:00 thm-vm sshd[1192]: Failed password for invalid user admin from 10.14.94.82 port 57697 ssh2
2025-08-13T15:56:36.311951+00:00 thm-vm sshd[1192]: Failed password for invalid user admin from 10.14.94.82 port 57697 ssh2
2025-08-13T15:56:47.119851+00:00 thm-vm sshd[1194]: Failed password for invalid user support from 10.14.94.82 port 57698 ssh2
2025-08-13T15:56:51.194083+00:00 thm-vm sshd[1194]: Failed password for invalid user support from 10.14.94.82 port 57698 ssh2
2025-08-13T15:57:01.783976+00:00 thm-vm sshd[1196]: Failed password for root from 10.14.94.82 po

2. Que utilizador foi criado e adicionado ao grupo "sudo"?

**Comando utilizado**
grep -E "useradd|adduser|groupadd|usermod|to group sudo" /var/log/auth.log

**Resultado**
name=xerxes
ubuntu@thm-vm:~$ grep -E "useradd|adduser|groupadd|usermod|to group sudo" /var/log/auth.log
2025-08-13T18:04:10.580438+00:00 thm-vm useradd[1451]: new group: name=xerxes, GID=1001
2025-08-13T18:04:10.580683+00:00 thm-vm useradd[1451]: new user: name=xerxes, UID=1001, GID=1001, home=/home/xerxes, shell=/bin/sh, from=/dev/pts/1
2025-08-13T18:04:29.425939+00:00 thm-vm usermod[1458]: add 'xerxes' to group 'sudo'
2025-08-13T18:04:29.426146+00:00 thm-vm usermod[1458]: add 'xerxes' to shadow group 'sudo'

4.Registos Genéricos do Sistema
4.1. Que versão do unzip estava instalada no sistema?
Comando:

grep -i "unzip /var/log/apt/history.log /var/log/dpkg.log

Resultado:6.0-28ubuntu4.1

[Explicação.]

2026-11-29T19:51:20.975119+00:00 thm-vm sudo:   ubuntu : TTY=pts/0 ; PWD=/home/ubuntu ; USER=root ; COMMAND=/usr/bin/grep 'failed password' /var/log/auth.log
ubuntu@thm-vm:~$ grep -i "unzip" /var/log/apt/history.log /var/log/dphg.log
/var/log/apt/history.log:Commandline: apt install zip unzip
/var/log/apt/history.log:Install: zip:amd64 (3.0-13ubuntu0.2), unzip:amd64 (6.0-28ubuntu4.1)
grep: /var/log/dphg.log: No such file or directory

4.2 Qual é a flag que você vê no histórico de bash de um dos usuários?
Comando
sudo grep -rn "THM{" /home/*/.bash_history /root/.bash_history 2>/dev/null

Resultado
THM{note_to_remember}
Ficheiro
/root/.bash_history:4:echo "THM{note_to_remember}" >> notes.txt
## 4.3 Tabela de IoCs
Tipo	           |    Valor	       |   Onde foi encontrado	    | Porque é suspeito

IP      | 10.14.94.82  | /var/log/auth.log       | Realizou várias tentativas falhadas de autenticação SSH, incluindo tentativas de acesso às contas

Util. alvo  criado | Utilizador alvo / criado   | /var/log/auth.log      |  Foram registadas tentativas de autenticação falhadas. As contas foram identificadas como utilizadores inválidos.

Utilizador criado |  xerxes (UID 1001; GID 1001)   | /var/log/auth.log   |  Foi criada uma nova conta de utilizador no sistema, com diretório pessoal /home/xerxes e shell /bin/sh 

Escalada de privilégios  | xerxes adicionado ao grupo sudo | /var/log/auth.log       | A atribuição de privilégios administrativos  a uma nova conta pode permitir a execução de comandos com permissões elevadas.

### 4.4 Mapa da Maquina
O atacante entrou pela porta 22/TCP. (sshd), visivel nas falhas de autenticação SSh (ssh2) vindas de 10.14.94.82
Outras portas/serviços visíveis nos registos: saída NTP na porta 123/UDP (systemd-timesyncd a tentar contactar servidores Ubuntu com timeout em 2026-11-30).
Portas abertas adicionais: os trechos colados não mostram a saída de ss -tulpn ou netstat -tulnp.

-------

## 5. Reflexão individual

Se o auth.log tivesse sido apagado:

O auth.log deveria ser apagado para outros livros ou sinais, como, o diário do sistema via journalctl (que guarda entradas do systemd e serviços mesmo quando um ficheiro de texto é removido ou alterado), os registos de sessão wtmp e btmp (consultados com last e lastb), /var/log/syslog, /var/log/audit/audit.log (se o auditd estiver ativo), o histórico de comandos dos utilizadores (~/.bash_history), as marcas temporais e alterações em /etc/passwd, /etc/group e /etc/sudoers, bem como /var/log/apt/history.log e /var/log/dpkg.log.

O que fazer antes do ataque: 
Encaminhar os logs em tempo real para um servidor de logs centralizado/remoto (fora da máquina comprometida), ativar regras de auditoria com auditd sobre ficheiros sensíveis e restringir permissões dos logs (com rotação e proteção contra apagamento indevido, como atributos de anexação chattr +a onde aplicável).

Qual medida teria impedido este ataque mais cedo e porquê:
Se o SSH com chaves (em conjunto com a desativação de PasswordAuthentication e PermitRootLogin no) teria travado logo as tentativas de força bruta por palavra-passe na porta 22, porque sem a chave privada correspondente o atacante não consegue autenticar-se. A firewall ajuda a limitar quem alcança a porta (e a detetar/bloquear o IP), enquanto a auditoria permite identificar o que ocorreu e responsabilizar/reconstruir os passos.

---------

## 6. Conclusão

A investigação permitiu identificar vários eventos relevantes para a segurança da máquina Linux thm-vm, incluindo tentativas repetidas de autenticação SSH, criação de uma nova conta de utilizador com privilégios administrativos e indícios de atividade de reconhecimento dos serviços Web.

As evidências recolhidas justificam uma investigação aprofundada, especialmente no que respeita à origem das tentativas de acesso, à legitimidade da conta xerxes e às chaves SSH identificadas.

Embora os registos analisados apontem para um possível comprometimento do sistema, não existem, até ao momento, elementos suficientes para confirmar definitivamente a autoria e a extensão do incidente.


5.1 Pergunta
Qual chamada de sistema Linux é comumente usada para executar um programa?
Resultado 
execve
Ficheiro
Abaixo está um fluxograma de alto nível de como funciona:execve
5.2 Pergunta
Um programa típico pode abrir um arquivo ou criar um processo contornando chamadas de sistema? (sim/Não)
Resultado 
Nao




Porta utilizada na tentativa de ataque:
[Indicar a porta e justificar com provas.]

4. Indicadores de Comprometimento (IoCs)
Tipo	Valor	Onde foi encontrado	Porque é suspeito
IP	[Valor]	[Log]	[Justificação]
Conta	[Valor]	[Log]	[Justificação]
Ficheiro	[Valor]	[Localização]	[Justificação]
5. Linha Temporal
Data	Hora	Acontecimento	Livro de origem
[Data]	[Hora]	[Acontecimento]	[Log]
6. Plano de Resposta
IoC / Problema	Medida de contenção e correção	Comando	Sessão
[Problema]	[Medida]	[Comando]	[Sessão]
7. Reflexão
7.1. Se o atacante tivesse apagado o auth.log, que outros livros ou sinais poderiam ainda contar a história? O que poderia ter sido feito antes do ataque para preservar os registos?

[Resposta pessoal.]

7.2. Das medidas aprendidas neste módulo (firewall, SSH com chaves, auditoria), qual teria impedido este ataque mais cedo? Porquê?

[Resposta pessoal.]

8. Conclusão

[Apresentar uma breve conclusão sobre a investigação, as provas encontradas e as medidas de segurança recomendadas.]
