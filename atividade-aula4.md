Aula 04: Acesso Remoto Seguro com OpenSSH e Redirecionamento de Portas no VirtualBox

Relatorio:
1) Charlie Ethan dos Santos Ugá Luna, 2024327037, 913-A, 29/11/2026
2) Conseguir configurar o acesso remoo via SSH a VM, usando o redirecionamento de Portas do modo NAT, fazendo o diagnostico de interfaces, rotas, sessões e portas TCP do linux e windows
3)  RAM: 1.5 GB, HardDisk: 32 GB, 1 processador. NAT e PLaca de Ponte, IP: 127.0.0.1/8
4) netplan status, dpkg -l | grep openssh-server, sudo apt update, sudo apt install -y openssh-server net-tools traceroute, systemctl status ssh, ifconfig, route -n, traceroute 8.8.8.8, w, ipconfig /all, netstat -an | findstr 5222, ssh -p 5222 administrador@127.0.0.1, 
5)  
    A. ![netplan-status](/imagens/aula4/aula4_netplan_status.png)
    B.
        a. ![grep openssh-server](/imagens/aula4/aula4_grep_openssh-server.png)
        b. ![sudo apt upadate](/imagens/aula4/aula4_sudo_apt_update.png)
        c. ![install openssh-server net-tools traceroute 1](/imagens/aula4/aula4_install_openssh-server_net-tools_traceroute_1.png)
           ![install openssh-server net-tools traceroute 2](/imagens/aula4/aula4_install_openssh-server_net-tools_traceroute_2.png)
        d. ![sysremctl status ssh](/imagens/aula4/aula4_systemctl_status_ssh.png)
    
    C. ![ifconfig](/imagens/aula4/aula4_ifconfig.png)
    D. ![route -n](/imagens/aula4/aula4_route_-n.png)
    E. ![traceroute 8.8.8.8](/imagens/aula4/aula4_traceroute_8.8.8.8.png)
    F. ![w](/imagens/aula4/aula4_w.png)
    G. ![ipconfig /all](/imagens/aula4/aula4_ipconfig.all.png)
    H. ![Porta 5222 antes](/imagens/aula4/aula4_netstat%20_-an_findstr_5222_antes.png)
    I. ![redirecionamento de portas](/imagens/aula4/aula4_redirecionamento_de_portas.png)
    J. ![Porta 5222 depois](/imagens/aula4/aula4_netstat%20_-an_findstr_5222_depois.png)
    K. 1[conectar via SSH](/imagens/aula4/aula4_ssh_-p_5222_vboxuser@127.0.0.1.png)
    L. ![Porta 5222 durante](/imagens/aula4/aula4_netstat_durante_a_sessao.png)
    M. ![w dentro da sessao SSH](/imagens/aula4/aula4_w_durantessessao_SSH.png)
    

6) ouve problemas no redirecionamento de porna no powershell porque assinatura digital da maquina virtual mudou, então foram usados os comandos ssh-keygen -R "[127.0.0.1]:5222" e ssh -p 5222 vboxuser@127.0.0.1 para resolver e acessar a VM normalmente
7) foi aprendido a como fazer o redirecionamento de rotas da Vm=M para o powershell atravez do SSH, aprendendo a criar o redirecionamento nas conrigurações da VM e conecatar no powershell.

Atividade: Relatório Técnico

Cada aluno registra as evidências no seu repositório de entrega (lsor-2026.2-sysdev-atividades-<nomedoaluno>).
Onde incorporar na estrutura do repositório

lsor-2026.2-sysdev-atividades-<nomedoaluno>/
├── README.md               # Adicionar o link para atividade-aula4.md
├── atividade-aula1.md
├── atividade-aula2.md
├── atividade-aula3.md
├── atividade-aula4.md      # NOVO: Relatório Técnico da Aula 04
└── imagens/
    ├── aula4_ifconfig.png
    ├── aula4_route.png
    ├── aula4_traceroute.png
    ├── aula4_netstat_antes.png
    ├── aula4_regra_virtualbox.png
    ├── aula4_netstat_listening.png
    ├── aula4_ssh_login.png
    ├── aula4_netstat_established.png
    └── aula4_w_pts0.png

Regras:

    O relatório é o arquivo atividade-aula4.md na raiz do repositório.
    Capturas de tela em imagens/, nomeadas aula4_descricao.png (minúsculas, sem espaços ou acentos).
    Referencie com caminho relativo: ![netstat LISTENING](imagens/aula4_netstat_listening.png).
    Cada evidência deve ter o comando executado, a saída obtida e a imagem.
    Adicione ao README.md do repositório um link para atividade-aula4.md.

Evidências obrigatórias

    Linux Guest: ifconfig (IP 10.0.2.15 e MAC); route -n (gateway 10.0.2.2); traceroute 8.8.8.8.
    Windows Host (netstat -an | findstr 5222): ANTES (vazio); regra SSH no VirtualBox; DEPOIS (LISTENING); DURANTE a sessão (ESTABLISHED).
    Sessão SSH: terminal logado via ssh -p 5222 administrador@127.0.0.1; comando w mostrando pts/0.

Modelo de Relatório (7 Passos) para atividade-aula4.md

    Identificação: nome completo, matrícula, turma (Técnico em Desenvolvimento de Sistemas 2026.02), data e título da prática.
    Objetivo: diagnóstico de rotas, controle de portas com netstat e acesso remoto SSH em ambiente NAT.
    Ambiente: configurações do host Windows e da VM Ubuntu Server 26.04 LTS no VirtualBox (modo de rede, IPs, porta redirecionada).
    Procedimento: instalação de net-tools/traceroute, verificação do openssh-server, uso de route -n, w, ipconfig, netstat -an e configuração do NAT, em ordem.
    Testes e Evidências: capturas e saídas dos comandos no Linux e no Windows.
    Problemas e Soluções: ao menos um problema (ex.: conexão recusada, porta em uso, erro de parâmetro) e a correção.
    Conclusão: utilidade dos comandos de auditoria e importância de entender o fluxo de portas em redes virtualizadas.

    