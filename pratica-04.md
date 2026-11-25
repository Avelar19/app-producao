# Prática: Etapa 4 — Testes HTTP e Acesso Remoto SSH

**Instituição:** UTFPR

**Disciplina:** Linux para Desenvolvedores e DevOps

**Data da prática:** 25/11/2026

**Projeto:** `app-producao`

## 1. Introdução

Nesta etapa, foram aplicados conceitos de diagnóstico HTTP por linha de comando, configuração persistente do shell Bash e governança de credenciais SSH. O objetivo foi atender aos requisitos 09 e 10 do projeto unificado, adotando medidas de segurança defensiva e preservando as configurações existentes do ambiente.

## 2. Auditoria inicial do ambiente

Antes de iniciar a prática, conferi a estrutura do projeto, o estado do Git, as ferramentas disponíveis e possíveis conflitos de configuração.

### Comandos executados

```bash
cd ~/app-producao
pwd
git status
git branch --show-current
git log -5 --oneline
ls -lh pratica-*.md
ls -ld backend backend/api logs
ls -lh backend/api/server.js
python3 --version
curl --version | head -n 1
ssh -V
ss -tuln | grep ':8080' || echo "Porta 8080 livre"
grep -nE 'APP_API_URL|alias check-api=' ~/.bashrc \
  || echo "Configurações ainda não encontradas"
ls -ld ~/.ssh 2>/dev/null
ls -l ~/.ssh/id_ed25519_app* 2>/dev/null
```

### Evidências observadas

```text
/home/thiago/app-producao
No ramo main
nothing to commit, working tree clean
main
c96e2e7 (HEAD -> main) feat: etapa 3 - ciclo de vida de processos, monitoramento e graceful shutdown
acd4a4f feat: etapa 2 - permissoes octais, configuracao e pipeline forense
97172b3 feat: etapa 1 - estrutura base, links simbolicos e limpeza
Python 3.14.4
curl 8.18.0
OpenSSH_10.2p1 Ubuntu-2ubuntu3.8
Porta 8080 livre
Configurações ainda não encontradas
```

Os relatórios `pratica-01.md`, `pratica-02.md` e `pratica-03.md` estavam presentes. O diretório `.ssh` já existia com permissão 700, e os arquivos `id_ed25519_app` e `id_ed25519_app.pub` ainda não existiam. A auditoria confirmou que o ambiente local estava apto para a prática; a sincronização com o repositório remoto não foi verificada nesse momento.

## 3. Atividade 1 — Execução e diagnóstico HTTP com Shell Scripting (Requisito 09)

### 3.1. Inicialização do servidor HTTP

```bash
cd ~/app-producao
python3 -m http.server 8080 --bind 127.0.0.1 --directory backend > logs/api.log 2>&1 &
API_PID=$!
echo "PID do servidor HTTP: $API_PID"
sleep 1
ss -tuln | grep 8080
curl -I http://localhost:8080/api/server.js
cat logs/api.log
```

O parâmetro adicional `--bind 127.0.0.1` restringiu o servidor à interface de loopback, evitando expor o diretório `backend` à rede local. A opção `--directory backend` definiu a raiz de arquivos servidos. O operador `>` redirecionou a saída padrão ao log, `2>&1` direcionou os erros ao mesmo destino e `&` iniciou o processo em segundo plano. A variável especial `$!` permitiu identificar o PID do processo iniciado.

### 3.2. Evidências da execução

```text
[1] 15942
PID do servidor HTTP: 15942
tcp   LISTEN 0      5      127.0.0.1:8080      0.0.0.0:*
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.14.4
Date: Wed, 25 Nov 2026 11:44:23 GMT
Content-type: text/javascript
Content-Length: 989
Last-Modified: Thu, 08 Oct 2026 22:51:17 GMT

127.0.0.1 - - [25/Nov/2026 08:44:23] "HEAD /api/server.js HTTP/1.1" 200 -
```

O comando `ss -tuln` permitiu verificar os sockets TCP e UDP em escuta com endereços numéricos, e o `grep` filtrou a porta 8080. O estado `LISTEN` confirmou que o servidor estava aguardando conexões TCP.

### 3.3. Análise crítica dos cabeçalhos HTTP

O comando `curl -I` envia uma requisição HTTP HEAD, solicitando os cabeçalhos sem transferir o corpo da resposta. Isso permite verificar a disponibilidade de um recurso e suas características de forma rápida.

| Informação | Interpretação |
|---|---|
| `HTTP/1.0 200 OK` | Indica a versão do protocolo na resposta e que a requisição foi atendida com sucesso. |
| `Server: SimpleHTTP/0.6 Python/3.14.4` | Identifica a implementação e a versão do servidor que respondeu. |
| `Date` | Indica a data e o horário da resposta em GMT. |
| `Content-type: text/javascript` | Identifica o tipo MIME do recurso como JavaScript. |
| `Content-Length: 989` | Indica o tamanho, em bytes, do conteúdo que seria enviado em uma resposta GET correspondente. |
| `Last-Modified` | Informa a data e o horário da última modificação do recurso. |

O resultado `200 OK` confirmou a disponibilidade HTTP do arquivo `server.js`. Entretanto, o servidor Python estava servindo arquivos estáticos: esse teste não comprova a execução da API Node.js nem a funcionalidade de suas rotas de negócio.

### 3.4. Configuração permanente de variáveis e aliases

```bash
cd ~/app-producao
cp ~/.bashrc ~/.bashrc.backup-etapa04
echo 'export APP_API_URL="http://localhost:8080"' >> ~/.bashrc
echo "alias check-api='curl -s -I \$APP_API_URL | head -n 1'" >> ~/.bashrc
source ~/.bashrc
echo "$APP_API_URL"
alias check-api
check-api
grep -nE 'APP_API_URL|alias check-api=' ~/.bashrc
```

### Evidências

```text
http://localhost:8080
alias check-api='curl -s -I $APP_API_URL | head -n 1'
HTTP/1.0 200 OK
122:export APP_API_URL="http://localhost:8080"
123:alias check-api='curl -s -I $APP_API_URL | head -n 1'
```

### Análise crítica do Bash

O arquivo `~/.bashrc` armazena configurações do Bash, como aliases, funções e variáveis de ambiente, e normalmente é carregado na inicialização de sessões interativas que não são de login. Ao adicionar uma configuração nesse arquivo, ela não passa automaticamente a existir em uma sessão que já está aberta.

O comando `source ~/.bashrc` executa o conteúdo atualizado no shell atual, permitindo utilizar imediatamente as novas configurações sem reiniciar o terminal. O comando `export` disponibiliza a variável aos processos filhos. O alias `check-api` funciona como um atalho para consultar o status HTTP da URL configurada: `curl -s -I` solicita os cabeçalhos em modo silencioso e `head -n 1` seleciona a primeira linha. O caractere de escape antes de `$APP_API_URL` no comando `echo` preserva a referência à variável para expansão no momento de execução do alias.

Foi criado um backup do `.bashrc` antes da alteração, como medida preventiva.

### 3.5. Encerramento controlado do servidor

```bash
cd ~/app-producao
ps -p "$API_PID" -o pid,user,args
kill "$API_PID"
sleep 1
ss -tuln | grep ':8080' || echo "Porta 8080 liberada"
ps -p "$API_PID" || echo "Servidor HTTP encerrado"
cat logs/api.log
git status --short
```

### Evidências

```text
PID do processo: 15942
Porta 8080 liberada
Servidor HTTP encerrado
127.0.0.1 - - [25/Nov/2026 08:44:23] "HEAD /api/server.js HTTP/1.1" 200 -
127.0.0.1 - - [25/Nov/2026 08:49:27] "HEAD / HTTP/1.1" 200 -
```

O processo foi encerrado com `kill`, direcionando o sinal SIGTERM ao PID identificado, em vez de utilizar o `pkill -f` proposto no enunciado. Essa escolha evitou atingir outros processos com comandos semelhantes. A porta foi liberada, os dois testes retornaram HTTP 200 e o `git status --short` não apresentou alterações.

## 4. Atividade 2 — Governança criptográfica SSH (Requisito 10)

### 4.1. Geração do par de chaves Ed25519

```bash
cd ~/app-producao
mkdir -p ~/.ssh
ssh-keygen -t ed25519 \
  -C "deploy@app-producao.local" \
  -f ~/.ssh/id_ed25519_app \
  -N ""
ls -l ~/.ssh/id_ed25519_app*
ssh-keygen -lf ~/.ssh/id_ed25519_app.pub
```

| Parâmetro | Finalidade |
|---|---|
| `-t ed25519` | Seleciona o algoritmo de assinatura digital Ed25519, baseado em criptografia de curva elíptica. |
| `-C` | Define um comentário para identificação da chave. |
| `-f` | Especifica o caminho da chave privada; a chave pública recebe o sufixo `.pub`. |
| `-N ""` | Define uma passphrase vazia, conforme solicitado para a simulação de CI/CD. |
| `-l` | Exibe a impressão digital da chave. |

### Evidências

```text
Generating public/private ed25519 key pair.
Your identification has been saved in /home/thiago/.ssh/id_ed25519_app
Your public key has been saved in /home/thiago/.ssh/id_ed25519_app.pub
-rw------- 1 thiago thiago 419 Nov 25 08:51 /home/thiago/.ssh/id_ed25519_app
-rw-r--r-- 1 thiago thiago 107 Nov 25 08:51 /home/thiago/.ssh/id_ed25519_app.pub
```

A verificação com `ssh-keygen -lf` confirmou uma chave Ed25519 de 256 bits com o comentário solicitado e uma impressão digital SHA256. O valor da impressão digital foi omitido por minimização de informações no relatório público.

Na autenticação SSH, a chave privada permanece no cliente e é utilizada para produzir uma assinatura criptográfica. O servidor verifica a assinatura com a chave pública autorizada, sem receber a chave privada. A ausência de passphrase permite automação não interativa, mas aumenta a importância de proteger o arquivo. Em CI/CD real, é recomendável utilizar credenciais dedicadas, armazenamento seguro de segredos, privilégios mínimos e mecanismos de rotação e revogação.

### 4.2. Hardening das permissões

```bash
cd ~/app-producao
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519_app
chmod 644 ~/.ssh/id_ed25519_app.pub
stat -c '%a %A %U:%G %n' \
  ~/.ssh \
  ~/.ssh/id_ed25519_app \
  ~/.ssh/id_ed25519_app.pub
if [ -f ~/.ssh/authorized_keys ]; then
  stat -c '%a %A %U:%G %n' ~/.ssh/authorized_keys
else
  echo "Arquivo authorized_keys ainda não existe"
fi
```

### Evidências

```text
700 drwx------ thiago:thiago /home/thiago/.ssh
600 -rw------- thiago:thiago /home/thiago/.ssh/id_ed25519_app
644 -rw-r--r-- thiago:thiago /home/thiago/.ssh/id_ed25519_app.pub
600 -rw------- thiago:thiago /home/thiago/.ssh/authorized_keys
```

### Fundamentação das permissões octais

No Linux, os valores 4, 2 e 1 representam leitura (r), escrita (w) e execução (x), respectivamente. Os três dígitos representam proprietário, grupo e outros usuários.

| Recurso | Octal | Simbólica | Fundamentação |
|---|---|---|---|
| Diretório `.ssh` | 700 | `rwx------` | O proprietário pode listar, modificar e atravessar o diretório; grupo e outros não recebem acesso. |
| Chave privada | 600 | `rw-------` | Somente o proprietário recebe leitura e escrita, protegendo o segredo criptográfico. |
| Chave pública | 644 | `rw-r--r--` | O proprietário pode modificar o arquivo; grupo e outros recebem apenas leitura no arquivo, sujeita às permissões do diretório. |
| `authorized_keys` | 600 | `rw-------` | Somente o proprietário recebe leitura e escrita, protegendo a integridade da lista de autorizações. |

Essas restrições dizem respeito às permissões discricionárias tradicionais do Linux; usuários privilegiados, como root, podem possuir capacidades adicionais. A chave pública não exige sigilo, mas sua integridade deve ser preservada.

### 4.3. Autorização de acesso e preservação das chaves existentes

A auditoria identificou que o arquivo `authorized_keys` já existia. Para evitar a perda das autorizações anteriores, foi criado um backup e a nova chave foi acrescentada somente se uma linha idêntica ainda não estivesse cadastrada.

```bash
cd ~/app-producao
cp -p ~/.ssh/authorized_keys \
  ~/.ssh/authorized_keys.backup-etapa04
if ! grep -Fxq "$(cat ~/.ssh/id_ed25519_app.pub)" ~/.ssh/authorized_keys; then
  printf '\n' >> ~/.ssh/authorized_keys
  cat ~/.ssh/id_ed25519_app.pub >> ~/.ssh/authorized_keys
  echo "Chave pública cadastrada com sucesso"
else
  echo "Chave pública já cadastrada"
fi
chmod 600 ~/.ssh/authorized_keys
if grep -Fxq "$(cat ~/.ssh/id_ed25519_app.pub)" ~/.ssh/authorized_keys; then
  echo "Chave do projeto autorizada com sucesso"
else
  echo "ERRO: chave não encontrada"
fi
stat -c '%a %A %U:%G %n' ~/.ssh/authorized_keys
ls -la ~/.ssh
git status --short
```

O comando `cp -p` preservou os atributos do arquivo de backup. As opções `-F`, `-x` e `-q` do `grep` verificaram a presença de uma linha literal completa sem imprimir seu conteúdo. O operador `>>` acrescentou a chave sem sobrescrever as autorizações existentes; o `printf` garantiu a separação entre as linhas.

### 4.4. Auditoria final da estrutura SSH

```text
Chave pública cadastrada com sucesso
Chave do projeto autorizada com sucesso
600 -rw------- thiago:thiago /home/thiago/.ssh/authorized_keys
total 24
drwx------  2 thiago thiago 4096 Nov 25 08:53 .
drwxr-x--- 31 thiago thiago 4096 Nov 25 08:49 ..
-rw-------  1 thiago thiago  204 Nov 25 08:53 authorized_keys
-rw-------  1 thiago thiago   96 Sep 28 17:04 authorized_keys.backup-etapa04
-rw-------  1 thiago thiago  419 Nov 25 08:51 id_ed25519_app
-rw-r--r--  1 thiago thiago  107 Nov 25 08:51 id_ed25519_app.pub
```

A auditoria confirmou as permissões solicitadas e a presença da nova chave na lista de autorizações. O Git permaneceu sem alterações. Nenhuma chave privada, conteúdo de chave pública ou conteúdo de `authorized_keys` foi incluído no relatório.

O procedimento prepara a autorização em arquivos locais. Não foi realizada uma conexão SSH efetiva, nem verificado se o daemon está ativo ou se utiliza esse arquivo de autorizações, pois esses testes não são exigidos pelo enunciado.

## 5. Atividade 3 — Pesquisa autônoma: Hardening do daemon OpenSSH

O arquivo `/etc/ssh/sshd_config` contém configurações do daemon OpenSSH. As diretivas abaixo foram estudadas teoricamente, sem alterar a configuração do serviço desta máquina.

```ini
PasswordAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
```

### 5.1. Diretivas fundamentais

- **PasswordAuthentication no:** desabilita o método de autenticação por senha do SSH, reduzindo a exposição a tentativas de adivinhação de senhas.
- **PermitRootLogin no:** impede o login SSH direto como root, independentemente do método de autenticação. O acesso administrativo deve ser concedido de forma controlada a usuários apropriados.
- **PubkeyAuthentication yes:** habilita a autenticação por chave pública, permitindo ao servidor verificar criptograficamente a identidade do cliente.

Em um ambiente que exige autenticação exclusivamente por chaves, também é necessário avaliar `KbdInteractiveAuthentication no`, os demais métodos disponíveis e a configuração efetiva de `AuthenticationMethods`. Alterações em produção exigem validação e testes para evitar bloqueios de acesso legítimo.

### 5.2. Por que a autenticação por senha na porta 22 representa um risco?

A porta TCP 22 é a porta padrão do SSH. Servidores expostos à internet podem ser descobertos por ferramentas automatizadas. Quando aceitam autenticação por senha, podem sofrer ataques de força bruta, que testam combinações de caracteres, ou ataques de dicionário, que testam senhas comuns e previsíveis. Também podem ser alvo de tentativas com credenciais previamente vazadas.

A exposição não implica necessariamente comprometimento, mas aumenta a superfície de ataque. Desabilitar os métodos de autenticação por senha e utilizar chaves criptográficas devidamente protegidas reduz essa superfície. A mudança da porta padrão, isoladamente, não substitui controles de autenticação e segurança.

## 6. Atividade 4 — Experimentação com Inteligência Artificial

### 6.1. Prompt utilizado

> No Linux, por que o cliente OpenSSH se recusa terminantemente a utilizar uma chave privada caso ela esteja com permissão 644 ou 777, exibindo o erro 'Permissions are too open'? Explique a fundamentação técnica de segurança defensiva por trás dessa decisão de projeto.

### 6.2. Análise e reflexão

Após consultar a inteligência artificial, compreendi que o cliente OpenSSH verifica as permissões de uma chave privada pertencente ao usuário atual antes de utilizá-la. Quando há permissões atribuídas ao grupo ou a outros usuários, a chave é rejeitada.

A permissão 644 permite que grupo e outros leiam o arquivo. A permissão 777 concede leitura, escrita e execução a todos. Embora a possibilidade efetiva de acesso também dependa das permissões dos diretórios e de outros controles do sistema, esses modos são considerados inadequados para uma chave privada pessoal.

No código-fonte do OpenSSH, a função `sshkey_perm_ok()`, em `authfile.c`, contém uma verificação equivalente a:

```c
if ((st.st_uid == getuid()) && (st.st_mode & 077) != 0)
```

A máscara octal `077` verifica os bits de permissão do grupo e de outros usuários. Para arquivos pertencentes ao usuário atual, a presença de qualquer um desses bits aciona a rejeição da chave.

Essa proteção está diretamente relacionada ao princípio do menor privilégio: cada usuário ou processo deve receber apenas as permissões necessárias para executar sua função. Como terceiros não precisam acessar a chave privada, a permissão 600 restringe leitura e escrita ao proprietário. A permissão 400 também pode ser adequada quando somente leitura é necessária.

A recusa representa uma abordagem de segurança defensiva (*fail-closed*), pois a chave insegura é ignorada em vez de utilizada normalmente. Isso reduz o risco de roubo de credenciais, personificação de identidade e acessos indevidos, especialmente quando a chave não possui passphrase.

Corrigir permissões não garante que uma chave anteriormente exposta permaneça secreta. Caso haja suspeita de comprometimento, é necessário revogar a autorização correspondente e substituir o par de chaves.

Nesta prática, não alterei a chave privada para 644 ou 777 para provocar o erro: a atividade solicitava uma análise teórica, e a permissão segura de 600 foi mantida.

## 7. Conclusão e validação dos requisitos

| Critério | Resultado |
|---|---|
| Requisito 09 — Inicialização e diagnóstico HTTP | Validado com status HTTP 200 e porta 8080 em escuta. |
| Requisito 09 — Configuração permanente do Bash | Variável e alias cadastrados e testados com sucesso. |
| Requisito 09 — Encerramento do servidor | Processo encerrado e porta liberada. |
| Requisito 10 — Geração Ed25519 | Par de chaves gerado com os parâmetros solicitados. |
| Requisito 10 — Hardening | Permissões 700, 600 e 644 verificadas. |
| Requisito 10 — Autorização e auditoria | Chave cadastrada e estrutura auditada com `ls -la`. |
| Pesquisa autônoma | Diretivas de segurança e riscos de autenticação por senha analisados. |
| Experimentação com IA | Fundamentação técnica e relação com o menor privilégio registradas. |

A prática permitiu compreender como ferramentas do Linux auxiliam no diagnóstico de serviços web e como o gerenciamento seguro de credenciais SSH contribui para a proteção de ambientes de desenvolvimento e automação. Os requisitos técnicos 09 e 10 foram atendidos no escopo solicitado. As configurações existentes foram preservadas, a exposição de serviços foi minimizada e nenhuma credencial privada foi incluída no projeto.

O envio deste relatório ao GitHub e a realização do questionário avaliativo constituem os próximos passos de fechamento da etapa.

## 8. Referências técnicas

- OpenSSH. Manual `sshd_config(5)`. <https://man.openbsd.org/sshd_config.5>
- OpenSSH. Manual `ssh(1)`. <https://man.openbsd.org/ssh>
- OpenSSH. Manual `sshd(8)`. <https://man.openbsd.org/sshd>
- OpenSSH. Manual `ssh-keygen(1)`. <https://man.openbsd.org/ssh-keygen>
- OpenSSH Portable. Código-fonte `authfile.c`. <https://github.com/openssh/openssh-portable/blob/master/authfile.c>
- GNU Bash. Bash Startup Files. <https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html>
- Python. Documentação do módulo `http.server`. <https://docs.python.org/3/library/http.server.html>
- curl. Manual de linha de comando. <https://curl.se/docs/manpage.html>
- ChatGPT. Experimentação com IA sobre permissões de chaves privadas OpenSSH, realizada em 25/11/2026.
