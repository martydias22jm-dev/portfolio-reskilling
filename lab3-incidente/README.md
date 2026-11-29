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
cat /var/log/syslog |head

bash
cat /var/log/syslog | grep CRON


Resultado:

ntp.ubuntu.com


Leitura:
[Explicar o significado do resultado.]

Livro: [Ficheiro de registo]
Hora: [Hora, se disponível]

Pergunta 2
Qual é a mensagem do kernel do Yama em /var/log/syslog

Comando:

bash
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

Tarefa 3 — Investigação do ataque
Pergunta 1

Comando:

bash
sudo grep "Failed password" /var/log/
grep "sshd.*Failed password" /var/log/auth.log | awk 
'{for(i=1;i<=NF;i++){if($i=="for")user=$(i+1);if($i=="from")ip=$(i+1)} print ip, user}' | sort | uniq -c | sort -nr


Resultado:

10.14.94.82


Leitura:
[Explicação.]

ubuntu@thm-vm:~$ grep -E "useradd|adduser|groupadd|usermod|to group sudo" /var/log/auth.log
2025-08-13T18:04:10.580438+00:00 thm-vm useradd[1451]: new group: name=xerxes, GID=1001
2025-08-13T18:04:10.580683+00:00 thm-vm useradd[1451]: new user: name=xerxes, UID=1001, GID=1001, home=/home/xerxes, shell=/bin/sh, from=/dev/pts/1
2025-08-13T18:04:29.425939+00:00 thm-vm usermod[1458]: add 'xerxes' to group 'sudo'
2025-08-13T18:04:29.426146+00:00 thm-vm usermod[1458]: add 'xerxes' to shadow group 'sudo'

Tarefa 4 — Investigação complementar
Pergunta 1 De acordo com os logs do gerenciador de pacotes da VM,
qual versão do unzip foi instalada no sistema?

Comando:

grep -i "unzip /var/log/apt/history.log /var/log/dpkg.log

Resultado:6.0-28ubuntu4.1


Leitura:
[Explicação.]

2026-11-29T19:51:20.975119+00:00 thm-vm sudo:   ubuntu : TTY=pts/0 ; PWD=/home/ubuntu ; USER=root ; COMMAND=/usr/bin/grep 'failed password' /var/log/auth.log
ubuntu@thm-vm:~$ grep -i "unzip" /var/log/apt/history.log /var/log/dphg.log
/var/log/apt/history.log:Commandline: apt install zip unzip
/var/log/apt/history.log:Install: zip:amd64 (3.0-13ubuntu0.2), unzip:amd64 (6.0-28ubuntu4.1)
grep: /var/log/dphg.log: No such file or directory

Pergunta 2 Qual é a flag que você vê no histórico de bash de um dos usuários?
Comando:sudo grep -rn "THM{" /home/*/.bash_history /root/.bash_history 2>/dev/null

Resultado
THM{note_to_remember}
Ficheiro
/root/.bash_history:4:echo "THM{note_to_remember}" >> notes.txt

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
