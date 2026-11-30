Aula 05: Estrutura de Diretórios do Linux (FHS) e Pastas Departamentais com Permissões

Relatorio:
1) Charlie Ethan dos Santos Ugá Luna, 2024327037, 913-A, 29/11/2026
2) conhecer a arvore de diretorios padrão do linux(FHS), entender para qye serve cada pasta importante do sistema e montar uma estrutura de pastas de departamento em que cada equipe acessa a sua propria pasta
3)  RAM: 1.5 GB, HardDisk: 32 GB, 1 processador. NAT e PLaca de Ponte, IP: 127.0.0.1/8
4) 
### Passo 1 — Explorando as Pastas do Sistema

Nesse passo eu apenas exploro e vejo as pastas do sistema para testar comandos para entrar em pastas, verificar a existenxia delas e ver seus itens

```bash
cd /
ls
ls -ld /bin /sbin
cd /etc
pwd
ls -F | head -n 15
sudo tail -n 10 /var/log/auth.log
```

![explorando pastas](/imagens/aula5/aula5_explorando_pastas_sistema1.png)
![explorando pastas](/imagens/aula5/aula5_explorando_pastas_sistema2.png)

A saida do `ls` mostra todas as pastas do sistema, a saida do `ls -F | head -n 15` mostra os 15 primeiros itens do diertorio atual enquanto o `sudo tail -n 10 /var/log/auth.log` mostra os 10 primeiros da pasta auth.log

### Passo 2 — Criando as Pastas dos Departamentos

Nesse passo eu crio as pastas e departamentos necessarios dentro da /srv, sendo elas ti-dept/projetos e vendas-dept/relatorios

```bash
cd /srv
sudo mkdir -p ti-dept/projetos vendas-dept/relatorios
ls -R
```

![cirando pastas departamento](/imagens/aula5/aula5_pastas_departamentos.png)

A saida do `ls -R` mostra que os dois departamentos e pastas foram criados com sucesso

### Passo 3 — Criando os Grupos e Adicionando os Usuários

Nesse passo eu crio os grupos ti-group e vendas-group, dando acesso a Fulano ao grupo de ti e acesso a Cicrano ao grupo de vendas, no fim confirindo se deu tudo certo

```bash
sudo groupadd ti-group
sudo groupadd vendas-group
sudo usermod -aG ti-group fulano
sudo usermod -aG vendas-group cicrano
id fulano
id cicrano
```

![grupos criados](/imagens/aula5/aula5_grupos_criados.png)
![usuarios adicionados](/imagens/aula5/aula5_adicionado_usuarios.png)
![confirmacao grupos e usuarios](/imagens/aula5/aula5_confirmacao_de_grupos_usuarios.png)

A saida do `id fulano` e `id cicrano` mostram que os dois grupos foram criados e os usuarios foram adicionados a eles

### Passo 4 — Definindo Donos e Permissões das Pastas

Nesse passo eu defino os donos e as permissões das pastas, o donoi sendo o vboxuser, aplico a permissão que o dono e o grupo fazem tudo (770) e por fim confiro se deu certo

```bash
ls -ld ti-dept vendas-dept
sudo chown -R vboxuser:ti-group ti-dept
sudo chown -R vboxuser:vendas-group vendas-dept
sudo chmod -R 770 ti-dept
sudo chmod -R 770 vendas-dept
ls -ld ti-dept vendas-dept
```

![definindo donos e pastas](/imagens/aula5/aula5_definindo_donos_permissoes_pastas.png)

O primeiro `ls -ld ti-dept vendas-dept` mostra que o dono e grupo são o root root, enquanto o segundo mostra que as alterações para vboxuser, ti-dept e vendas-dept, e as modificações de permissões foram realizadas

### Passo 5 — Criando um Arquivo Confidencial

Nesse passo eu crio um arquivo dentro da pasta de TI onde apenas o dono e grupo podem leer e escrever (660)

```bash
sudo touch ti-dept/projetos/arquitetura_rede.txt
sudo chown vboxuser:ti-group ti-dept/projetos/arquitetura_rede.txt
sudo chmod 660 ti-dept/projetos/arquitetura_rede.txt
ls -l ti-dept/projetos/
```

![arquivo confidencial](/imagens/aula5/aula5_criando_arquivo_confidencial.png)

a saida do `ls -l ti-dept/projetos/` mostra que que o arquivo confidencial foi criado com sucesso e com suas permissões

5) 
### Teste A —  Usuário do grupo de TI (fulano) — acesso permitido
Nesse teste vemos o usuario Fulano tentando acessar o grupo de TI e vendas

```bash
su - fulano
whoami
pwd
cd /srv/ti-dept
ls -l projetos/
echo "Rede do lab: 172.20.20.0/22" >> projetos/arquitetura_rede.txt
cat projetos/arquitetura_rede.txt
```

![testeA](/imagens/aula5/aula5_testeA.png)

o `cd /srv/ti-dept` e `ls -l projetos/` mostram que o Fulano tem acesso ao departamento de TI, e `cat projetos/arquitetura_rede.txt` mostra que ele tem permissão para criar arquivos

### Teste B — Usuário de outro departamento (cicrano) — acesso negado
Nesse teste vemos usuario cicrano tentando acessar o grupo de TI e o grupo de vendas

```bash
su - cicrano
cd /srv/ti-dept
cd /srv/vendas-dept
ls
```

![testeB](/imagens/aula5/aula5_testeB.png)

o `cd /srv/ti-dept` mostra que o Cicrano não tem acesso ao departamento de TI enquanto o `cd /srv/vendas-dept` e `ls` mostra que ele tem acesso ao departamento de vendas

### Teste C — Usuário sem departamento (novato) — acesso negado nas duas pastas

Nesse teste vemos o usuario Novato tentando acessar os dois grupos

```bash
su - novato
cd /srv/ti-dept
cd /srv/vendas-dept
```

![TesteC](/imagens/aula5/aula5_testeC.png)

O `cd /srv/ti-dept` e `cd /srv/vendas-dept` mostram que o Novato não tem acesso a nenhum dos dois departamentos

### Desafio de Laboratório

Nesse desafio eu faço todos os 5 passos passos parea uma nova pasta e testando o acesso do usuario Beltrano

```bash
sudo groupadd diretoria-group
sudo usermod -aG diretoria-group beltrano
id beltrano
sudo chown -R vboxuser:diretoria-group diretoria-dept
sudo chmod -R 770 diretoria-dept
ls -ld diretoria-dept
sudo touch diretoria-dept/orcamento.txt
sudo chown vboxuser:diretoria-group diretoria-dept/orcamento.txt
ls -l diretoria-dept/
su - beltrano
cd /srv/diretoria-dept
ls -l
echo "revisado por Beltrano" >> orcamento.txt
cat orcamento.txt
```

![desafio laboratorio](/imagens/aula5/aula5_desafio_laboratorio1.png)
![desafio laboratorio](/imagens/aula5/aula5_desafio_laboratorio2.png)
![desafio laboratorio](/imagens/aula5/aula5_desafio_laboratorio3.png)
![desafio laboratorio](/imagens/aula5/aula5_desafio_laboratorio4.png)

os comandos `id beltrano`, `ls -ld diretoria-dept`, `ls -l diretoria-dept/`, `ls -l` e `cat orcamento.txt` mostram quie cada um dos comandos feitos no desafio foram feitos com sucesso

### Tabela de comandos

| Comando | O que significa / o que faz |
| :--- | :--- |
| cd /etc | ele entra no diretorio /etc, onde fica os arquivos do sistema em geral |
| pwd | ele mostra o caminho completo do diretorio que você está no momento |
| ls -F, ls -R, ls -ld | eles servem para listar os conteudos, -F para identificar o tipo de cada item, -R lista as pastas e subpastas em partes menores, -ld mostra od detalhes da propria pasta, como as permissões e donos |
| sudo tail -n 10 /var/log/auth.log | executa como o admnistrador mostrando as ultimas 10 linhas do arquivo de log de autitenticação |
| mkdir -p | cria uma pasta e também cria todas as subpastas que vem depois ou pastas anteriores caso elas já não existam |
| groupadd | ele cria um novo grupo de usuarios |
| usermod -aG | ele adicona um usuario a um grupo sem tirar ele dos outros que está inserido |
| id | mostra os numeros de identificção e todos os grupos que o usuario faz parte |
| chown -R dono:grupo | muda o dono e o grupo de uma pasta ou arquivo, isso com tudo dentro dela |
| chmod 770 / chmod 660 | muda as permissões de acesso, 770 dá acesso total ao dono e o grupo e bloqueia os outros, enquanto o 660 dá acesso limitado ao dono e o grupo |
| touch | ele cria um arquivo vazio |
| su - x su | os dois servem para trocar de usuario, o su - carrega tudo do usuario fazendo um login novo, enquanto o su deixa o ambiente e pasta do usuario anterior |
| whoami | mostra o nome do usuario que você está logado |

6) no desafio de laboratorio acabei esquecendo de colocar o 770 no sudo chmod -R, para resolver apenas tive que refazer o comando agora com o 770 colocado
7) Isso tudo é importante para evitar problemas de organização como alguem de outro grupo entar no seu grupo e acbar mexendo onde não deveria, e problemas de segurança como alguem querendo bagunças e/ou excluir arquivos e estruturas imporatantes de proposito

Atividade: Relatório Técnico
Cada aluno registra a prática no seu repositório de entrega (lsor-2026.2-sysdev-atividades-<nomedoaluno>), mantendo a mesma estrutura usada nas aulas anteriores.
6.1. Onde incorporar na estrutura do repositório

lsor-2026.2-sysdev-atividades-<nomedoaluno>/
├── README.md               # Adicionar o link para atividade-aula5.md
├── atividade-aula1.md
├── atividade-aula2.md
├── atividade-aula3.md
├── atividade-aula4.md
├── atividade-aula5.md      # NOVO: Relatório Técnico da Aula 05
└── imagens/
    ├── ... (imagens das aulas anteriores)
    ├── aula5_ls_raiz.png
    ├── aula5_bin_sbin.png
    ├── aula5_etc_pwd.png
    ├── aula5_auth_log.png
    ├── aula5_mkdir_ls_r.png
    ├── aula5_grupos_id.png
    ├── aula5_chown_chmod.png
    ├── aula5_arquivo_660.png
    ├── aula5_teste_a_fulano.png
    ├── aula5_teste_b_cicrano.png
    ├── aula5_teste_c_novato.png
    └── aula5_desafio_*.png

Regras (as mesmas das aulas anteriores):

    O relatório é o arquivo atividade-aula5.md, na raiz do repositório.
    As capturas de tela ficam em imagens/, nomeadas aula5_descricao.png (minúsculas, sem espaços nem acentos).
    Referencie as imagens com caminho relativo: ![Teste A](imagens/aula5_teste_a_fulano.png).
    Adicione ao README.md do repositório um link para atividade-aula5.md.

6.2. Como escrever cada evidência

O relatório não é um álbum de prints. Cada passo deve ser contado em três partes, sempre nesta ordem:

    Texto explicando o que você está fazendo e por quê, com suas palavras (ex.: "Agora vou dar ao grupo ti-group a posse da pasta para que só a equipe de TI consiga acessá-la").
    Bloco de código com os comandos exatamente como você digitou.
    Print da execução, mostrando o comando e a saída no terminal da sua VM. O prompt (administrador@ubuntu-server ou fulano@ubuntu-server) deve aparecer no print, para confirmar quem executou.

Depois do print, escreva uma ou duas frases interpretando o resultado (o que a saída mostra e se era o esperado).

Exemplo de como um passo deve ficar no atividade-aula5.md:

### Passo 4 — Donos e permissões das pastas

Neste passo eu transfiro a posse das pastas dos departamentos para o usuário
`administrador` e para o grupo de cada departamento. Em seguida, aplico a
permissão 770, para que só o dono e os membros do grupo possam entrar na pasta.

```bash
sudo chown -R administrador:ti-group /srv/ti-dept
sudo chown -R administrador:vendas-group /srv/vendas-dept
sudo chmod -R 770 /srv/ti-dept /srv/vendas-dept
ls -ld /srv/ti-dept /srv/vendas-dept
```

![Donos e permissões das pastas](imagens/aula5_chown_chmod.png)

A saída do `ls -ld` mostra `drwxrwx---`, com dono `administrador` e o grupo
de cada departamento. Ou seja, os outros usuários ficaram sem nenhum acesso,
como esperado.

6.3. Evidências obrigatórias

    Passo 1: ls na raiz; ls -ld /bin /sbin (links simbólicos); pwd e ls -F | head -n 15 em /etc; leitura do auth.log (ou journalctl).
    Passo 2: mkdir -p e a árvore mostrada por ls -R.
    Passo 3: criação dos grupos, usermod -aG e a saída de id fulano e id cicrano.
    Passo 4: ls -ld antes (dono root) e depois (drwxrwx---).
    Passo 5: arquivo com -rw-rw----.
    Testes A, B e C: acesso permitido para fulano e Permission denied para cicrano e novato.
    Desafio: todos os comandos e os testes com beltrano (permitido) e fulano (bloqueado).


6.5. Modelo de Relatório (7 Passos) para atividade-aula5.md

    Identificação: nome completo, matrícula, turma (Técnico em Desenvolvimento de Sistemas 2026.02), data e título da prática.
    Objetivo: o que foi praticado (pastas do FHS, criação de diretórios com mkdir -p, grupos e permissões de pastas departamentais).
    Ambiente: VM ubuntu-server (Ubuntu Server 26.04 LTS, 768 MB de RAM, 1 CPU) no VirtualBox e usuários utilizados nos testes.
    Procedimento: os Passos 1 a 5, cada um com texto + bloco de código + print + interpretação, como no exemplo da seção 6.2.
    Testes: Testes A, B e C e o Desafio, no mesmo formato, e a tabela de comandos da seção 6.4.
    Problemas e Soluções: ao menos um problema encontrado (ex.: esquecer o sudo, usar su sem hífen, grupo que não "pegou" até um novo login) e como foi resolvido.
    Conclusão: por que separar pastas por grupo e usar permissões restritas é importante para a segurança de um servidor.
