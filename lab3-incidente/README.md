Laboratório Avaliativo 3 — Investigação de Incidente Linux

Curso: Reskilling
Módulo: Linux e Cibersegurança
Ambiente:** TryHackMe — Linux Logging for SOC
Tarefas avaliadas:** 2, 3 e 4
Formador: Péricles Borges
Data: 20 de novembro de 2026

1. Resumo Executivo

**Enquadramento do incidente**
No decorrer da investigação ao sistema Linux thm-vm, foram examinados vários registos do sistema, incluindo os ficheiros de autenticação (auth.log), os registos de acessos Web (access.log), os ficheiros de auditoria e os registos relacionados com o funcionamento do kernel.

. Principais constatações
O propósito da investigação foi detetar eventuais acessos indevidos, modificações nas contas de utilizadores, formas de manter o acesso ao sistema e outras atividades anormais que pudessem colocar em risco a segurança da máquina.

2.1. Ocorrências identificadas
Ao longo da análise dos registos, foram detetadas as seguintes situações:

- Tentativas de acesso por SSH: foram identificadas seis tentativas de autenticação sem sucesso, com origem no endereço IP 10.14.94.82. Estas tentativas foram direcionadas às contas root, admin e support, no dia 13/08/2025, entre as 15:56:18 e as 15:57:01.

- Criação de uma nova conta: no mesmo dia, às 18:04:10, foi criada uma nova conta com o nome xerxes, à qual foi atribuído o UID 1001 e criado o diretório pessoal /home/xerxes.

- Concessão de permissões administrativas: às 18:04:29, a conta xerxes foi integrada no grupo sudo, permitindo-lhe executar operações com privilégios de administrador.

- Indícios de manutenção de acesso através de SSH: foram encontradas chaves de autenticação nos ficheiros authorized_keys das contas ubuntu e root. É necessário verificar se estas chaves pertencem a utilizadores legítimos ou se foram introduzidas sem autorização.

- Possível reconhecimento dos serviços Web: a análise dos registos do Apache identificou pedidos associados a ferramentas como DirBuster, Nmap NSE e cURL. Este comportamento poderá indicar tentativas de recolha de informação sobre os serviços disponíveis e possíveis pontos vulneráveis.

2.2. Análise do nível de risco
Os resultados obtidos durante a investigação revelam vários sinais de possível invasão da máquina, especialmente devido à existência de tentativas de acesso por SSH, à criação de uma nova conta e à atribuição de permissões administrativas.

Entre os acontecimentos analisados, destaca-se a criação do utilizador xerxes e a sua posterior inclusão no grupo sudo. Estas ações merecem especial atenção, pois podem indicar uma tentativa de garantir acesso continuado ao sistema e conseguir controlo com privilégios elevados.

Apesar dos indícios encontrados, ainda não existem provas suficientes para confirmar que as tentativas de acesso provenientes do IP 10.14.94.82 estão diretamente relacionadas com a criação da conta xerxes. Por esse motivo, é necessário continuar a investigação e cruzar os diferentes registos para esclarecer a origem e a sequência dos acontecimentos.

**Recomendações**
Sugere-se aplicar as seguintes ações para conter o risco e reforçar a segurança do ambiente:

1-Validar o IP 10.14.94.82: Confirmar se este endereço pertence a uma origem autorizada ou se representa atividade hostil.
2-Auditar a conta xerxes: averiguar se a conta é legítima e rever se deve continuar com permissões administrativas.
3-Inspecionar chaves SSH: Examinar os ficheiros authorized_keys dos utilizadores ubuntu e root em busca de chaves desconhecidas ou indevidas.
4-Consultar o auditd: Analisar os registos de auditoria para detetar comandos executados, acessos a ficheiros sensíveis ou eventual descarga de utilitários.
5-Endurecer o SSH: Limitar quem pode ligar-se ao serviço e desativar mecanismos de autenticação dispensáveis.
6-Manter vigilância contínua: Acompanhar de forma regular os logs de autenticação, do sistema operativo e do tráfego Web.


2. Provas da Investigação
Tarefa 2 — Reconhecimento da máquina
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

**Leitura**
Durante a análise dos registos do sistema, foram identificadas várias mensagens do serviço systemd-timesyncd, no dia 30/11/2026, entre as 00:13:28 e as 00:13:48. Estas mensagens indicam que a máquina tentou estabelecer comunicação com diferentes servidores NTP da Ubuntu, através da porta UDP 123, mas não recebeu resposta dentro do tempo previsto. Esta situação poderá estar relacionada com problemas de conectividade, bloqueios na firewall ou indisponibilidade dos servidores externos. Embora não represente diretamente uma evidência de ataque, é um acontecimento relevante, pois falhas na sincronização da hora podem dificultar a análise e a ordenação cronológica dos eventos de segurança.

2.2. Qual é a mensagem do kernel proveniente do Yama em /var/log/syslog?
grep -i "yama" /var/log/syslog

Resultado:
becoming mindful

Leitura:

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
**Explicação**
Esta mensagem indica que o mecanismo de segurança Yama foi inicializado. Este módulo acrescenta restrições ao acesso entre processos, ajudando a impedir que um processo aceda indevidamente a informações de outro.
Durante a análise dos registos do kernel, foram identificadas mensagens de inicialização dos mecanismos de segurança do Linux, nos dias 13/08/2025 e seguintes, às 13:41:48 e às 13:57:19 entre outras. Estes mecanismos, como LSM, Yama e Landlock, ajudam a proteger o sistema e controlar as permissões dos processos. A repetição das mensagens poderá indicar um reinício do sistema. Não representam, por si só, evidências de ataque, mas justificam a verificação dos registos de inicialização.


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


**3. — Investigação do ataque**
 3.1. Que endereço IP falhou o início de sessão em vários utilizadores via SSH
Comando:
sudo grep "Failed password" /var/log/
grep "sshd.*Failed password" /var/log/auth.log | awk 
'{for(i=1;i<=NF;i++){if($i=="for")user=$(i+1);if($i=="from")ip=$(i+1)} print ip, user}' | sort | uniq -c | sort -nr

Resultado:
10.14.94.82

Leitura:
ubuntu@thm-vm:~$ grep "sshd.*Failed password" /var/log/auth.log
2025-08-13T15:56:18.903048+00:00 thm-vm sshd[1176]: Failed password for root from 10.14.94.82 port 57696 ssh2
2025-08-13T15:56:31.754409+00:00 thm-vm sshd[1192]: Failed password for invalid user admin from 10.14.94.82 port 57697 ssh2
2025-08-13T15:56:36.311951+00:00 thm-vm sshd[1192]: Failed password for invalid user admin from 10.14.94.82 port 57697 ssh2
2025-08-13T15:56:47.119851+00:00 thm-vm sshd[1194]: Failed password for invalid user support from 10.14.94.82 port 57698 ssh2
2025-08-13T15:56:51.194083+00:00 thm-vm sshd[1194]: Failed password for invalid user support from 10.14.94.82 port 57698 ssh2
2025-08-13T15:57:01.783976+00:00 thm-vm sshd[1196]: Failed password for root from 10.14.94.82 po

**3.2. Que utilizador foi criado e adicionado ao grupo "sudo"?**

**Comando utilizado**
grep -E "useradd|adduser|groupadd|usermod|to group sudo" /var/log/auth.log

**Resultado**
name=xerxes
ubuntu@thm-vm:~$ grep -E "useradd|adduser|groupadd|usermod|to group sudo" /var/log/auth.log
2025-08-13T18:04:10.580438+00:00 thm-vm useradd[1451]: new group: name=xerxes, GID=1001
2025-08-13T18:04:10.580683+00:00 thm-vm useradd[1451]: new user: name=xerxes, UID=1001, GID=1001, home=/home/xerxes, shell=/bin/sh, from=/dev/pts/1
2025-08-13T18:04:29.425939+00:00 thm-vm usermod[1458]: add 'xerxes' to group 'sudo'
2025-08-13T18:04:29.426146+00:00 thm-vm usermod[1458]: add 'xerxes' to shadow group 'sudo'

**4.Registos Genéricos do Sistema**
**4.1. Que versão do unzip estava instalada no sistema?**
Comando:

grep -i "unzip /var/log/apt/history.log /var/log/dpkg.log

Resultado:6.0-28ubuntu4.1

Leitura:
2026-11-29T19:51:20.975119+00:00 thm-vm sudo:   ubuntu : TTY=pts/0 ; PWD=/home/ubuntu ; USER=root ; COMMAND=/usr/bin/grep 'failed password' /var/log/auth.log
ubuntu@thm-vm:~$ grep -i "unzip" /var/log/apt/history.log /var/log/dphg.log
/var/log/apt/history.log:Commandline: apt install zip unzip
/var/log/apt/history.log:Install: zip:amd64 (3.0-13ubuntu0.2), unzip:amd64 (6.0-28ubuntu4.1)
grep: /var/log/dphg.log: No such file or directory

**4.2 Qual é a flag que você vê no histórico de bash de um dos usuários?**
Comando
sudo grep -rn "THM{" /home/*/.bash_history /root/.bash_history 2>/dev/null

Resultado
THM{note_to_remember}
Ficheiro
/root/.bash_history:4:echo "THM{note_to_remember}" >> notes.txt

## 4.3 Tabela de IoCs
Tipo	       |    Valor	       |   Onde foi encontrado	    | Porque é suspeito

IP      | 10.14.94.82  | /var/log/auth.log       | Realizou várias tentativas falhadas de autenticação SSH, incluindo tentativas de acesso às contas

Util. alvo  criado | Utilizador alvo / criado   | /var/log/auth.log      |  Foram registadas tentativas de autenticação falhadas. As contas foram identificadas como utilizadores inválidos.

Utilizador criado |  xerxes (UID 1001; GID 1001)   | /var/log/auth.log   |  Foi criada uma nova conta de utilizador no sistema, com diretório pessoal /home/xerxes e shell /bin/sh 

Escalada de privilégios  | xerxes adicionado ao grupo sudo | /var/log/auth.log       | A atribuição de privilégios administrativos  a uma nova conta pode permitir a execução de comandos com permissões elevadas.

### 4.4 Mapa da Maquina
A tentativa de acesso do atacante ocorreu através da porta 22/TCP, associada ao serviço SSH (sshd), conforme demonstram as falhas de autenticação SSH2 provenientes do endereço IP 10.14.94.82.
Nos restantes registos, foi identificada comunicação NTP através da porta 123/UDP, com tentativas de contacto aos servidores Ubuntu que terminaram sem resposta em 30/11/2026.
Relativamente a outras portas abertas, não existem informações suficientes nos registos analisados, uma vez que não foi apresentada a saída dos comandos ss -tulpn ou netstat -tulnp.



## 5. Reflexão individual

Se o auth.log tivesse sido apagado:

Se o atacante tivesse apagado o auth.log, que outros registos poderiam ajudar na investigação?
Mesmo que o ficheiro auth.log fosse eliminado, ainda seria possível encontrar informações noutros locais do sistema, como o diário do sistema (journalctl), os registos de sessões wtmp e btmp, o ficheiro /var/log/syslog e os registos de auditoria (audit.log), caso o serviço estivesse ativo. Também poderiam ser analisados o histórico de comandos dos utilizadores (.bash_history), as alterações aos ficheiros de contas e permissões, bem como os registos de instalação e remoção de programas.

Como prevenir a perda dos registos antes do ataque:

Seria importante guardar automaticamente os registos num servidor externo, ativar o sistema de auditoria (auditd) e proteger os ficheiros de log contra alterações ou eliminações não autorizadas. Desta forma, mesmo que a máquina fosse comprometida, existiriam outras fontes de informação para investigar o incidente.

2. Qual das medidas de segurança teria impedido o ataque mais cedo e porquê?
A utilização de autenticação SSH através de chaves, juntamente com a desativação do acesso por palavra-passe e do login direto de root, teria sido uma das medidas mais eficazes para evitar as tentativas de força bruta. Isto porque o acesso passaria a depender de uma chave privada válida, dificultando a entrada de pessoas não autorizadas. A firewall também permitiria restringir as ligações à porta 22 e bloquear endereços IP suspeitos. Por sua vez, a auditoria ajudaria a detetar atividades anormais e a identificar as ações realizadas no sistema.
---------

## 6. Conclusão

A análise realizada permitiu detetar diversas situações importantes para a segurança da máquina Linux thm-vm, nomeadamente várias tentativas de acesso por SSH, a criação de uma nova conta com permissões de administrador e possíveis atividades de exploração dos serviços Web.

Os dados encontrados demonstram a necessidade de aprofundar a investigação, sobretudo para identificar a origem das tentativas de acesso, confirmar se a conta xerxes foi criada de forma legítima e verificar a autenticidade das chaves SSH encontradas.

Apesar dos indícios apontarem para uma possível invasão do sistema, as informações disponíveis ainda não permitem confirmar com certeza quem realizou as ações nem determinar a dimensão total do incidente.

