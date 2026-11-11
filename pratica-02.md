
# Prática — Etapa 2: Permissões e Auditoria de Logs

**Disciplina:** Linux para Desenvolvedores e DevOps — UTFPR

## Atividade 1 — Hardening de Permissões e Análise Crítica

### 1. Aplicação das permissões

Foram executados os seguintes comandos no diretório `~/app-producao`:

```bash
chmod 755 config logs backend frontend
chmod 644 backend/api/server.js config/env.template
chmod 600 backend/.env
ls -ld backend
ls -l backend/.env
```

A validação confirmou que o diretório `backend` possui permissão `755` (`drwxr-xr-x`) e que o arquivo `backend/.env` possui permissão `600` (`-rw-------`).

### 2. O que significa a permissão 600?

A permissão octal `600` determina que somente o proprietário do arquivo pode realizar operações de leitura e escrita.

- Dono: `6` = leitura (4) + escrita (2).
- Grupo: `0` = nenhuma permissão.
- Outros: `0` = nenhuma permissão.

Nenhuma categoria recebe permissão de execução. Essa configuração permite restringir o acesso a informações sensíveis.

### 3. Por que o arquivo backend/.env exige a permissão 600?

O arquivo `.env` normalmente contém configurações privadas da aplicação, como senhas, tokens de autenticação e credenciais de acesso a bancos de dados.

A permissão `600` impede que outros usuários comuns do sistema leiam ou alterem diretamente essas informações, desde que não sejam o proprietário do arquivo.

Essa proteção contribui para reduzir riscos de vazamento de credenciais e alterações não autorizadas. Em servidores reais, também é necessário proteger backups, processos e usuários privilegiados.

### 4. Por que chmod 777 é considerado uma falha crítica?

A permissão `777` concede leitura, escrita e execução ao dono, ao grupo e a todos os demais usuários.

Em diretórios de aplicações web, isso permite que usuários ou processos não autorizados modifiquem, removam ou adicionem arquivos.

Caso um invasor consiga gravar um script malicioso em um diretório no qual o servidor permita sua execução, poderá existir risco de execução remota de código.

Por esse motivo, deve-se aplicar o princípio do menor privilégio, concedendo apenas as permissões necessárias para o funcionamento da aplicação.



## Atividade 2 — Edição de Configurações no Terminal

### 1. Edição do arquivo .env

Utilizei o editor de terminal Nano para modificar as configurações da aplicação.

Executei o comando:

```bash
nano backend/.env
```

Dentro do editor, localizei a variável `PORT`, alterei seu valor para `8080` e adicionei a diretiva `MAX_REQUEST_LIMIT=100`, preservando as demais configurações existentes.

### 2. Atalhos utilizados

- `Ctrl + O`: salvar as alterações no arquivo.
- `Enter`: confirmar o nome do arquivo.
- `Ctrl + X`: sair do editor Nano.

### 3. Validação das alterações

Para verificar as duas configurações sem expor outras variáveis sensíveis, executei:

```bash
grep -E '^(PORT|MAX_REQUEST_LIMIT)=' backend/.env
```

Resultado:

```text
PORT=8080
MAX_REQUEST_LIMIT=100
```

Também verifiquei as permissões utilizando:

```bash
ls -l backend/.env
```

O resultado confirmou que a permissão `600` (`-rw-------`) permaneceu aplicada, restringindo leitura e escrita ao proprietário do arquivo.

**Conclusão:** as configurações foram atualizadas com sucesso e o arquivo manteve as permissões de segurança exigidas.


## Atividade 3 — Mineração Forense de Logs

### 1. Identificação de ataque de força bruta

Para identificar o endereço IP responsável pelo maior número de tentativas de login com erro HTTP 401, executei:

```bash
grep -E '"POST /api/v1/login HTTP/[^"]+" 401 ' logs/access.log | awk '{print $1}' | sort | uniq -c | sort -nr
```

**Explicação do pipeline:**

- `grep -E`: filtra as requisições POST ao endpoint `/api/v1/login` que retornaram HTTP 401.
- `awk '{print $1}'`: extrai o endereço IP presente na primeira coluna.
- `sort`: ordena os endereços IP para permitir o agrupamento.
- `uniq -c`: conta quantas vezes cada endereço IP aparece.
- `sort -nr`: ordena os resultados numericamente, do maior para o menor.

**Resultado obtido:**

```text
10 192.168.1.15
 3 10.0.0.99
```

O IP `192.168.1.15` registrou 10 tentativas de autenticação malsucedidas, representando um possível comportamento de força bruta. A confirmação de um ataque exigiria análise adicional.

### 2. Identificação de falhas críticas HTTP 500

Executei:

```bash
grep -E '" 500 ' logs/access.log | wc -l
```

**Explicação:**

- `grep -E '" 500 '`: identifica requisições com código de resposta HTTP 500.
- `wc -l`: conta a quantidade de linhas retornadas pelo filtro.

**Resultado:** 4 requisições apresentaram erro HTTP 500 (Internal Server Error).

Esse código indica que o servidor encontrou uma condição inesperada ao processar a requisição.

### 3. Geração do relatório consolidado de incidentes

Para identificar e agrupar os IPs que produziram erros HTTP 4xx ou 5xx, executei:

```bash
awk 'match($0, /" [45][0-9][0-9] /) {print $1}' logs/access.log | sort | uniq -c | sort -nr > logs/relatorio-incidentes.txt
```

**Explicação do pipeline:**

- `awk`: analisa cada linha do log.
- `match($0, /" [45][0-9][0-9] /)`: identifica respostas HTTP com códigos entre 400 e 599.
- `{print $1}`: extrai o IP da primeira coluna.
- `sort`: ordena os endereços IP.
- `uniq -c`: agrupa e contabiliza as ocorrências.
- `sort -nr`: organiza os resultados em ordem decrescente de quantidade.
- `>`: redireciona a saída para o arquivo `logs/relatorio-incidentes.txt`.

**Resultado consolidado:**

```text
10 192.168.1.15
 4 172.16.0.8
 4 10.0.0.45
 3 10.0.0.99
```

Foram identificadas 21 respostas de erro HTTP 4xx/5xx, distribuídas entre quatro endereços IP.

### 4. Conclusão da análise forense

A análise demonstrou como pipelines Linux permitem extrair informações relevantes de logs sem a necessidade de ferramentas gráficas.

O IP `192.168.1.15` apresentou o maior número de falhas de login, com 10 ocorrências HTTP 401. O servidor também registrou quatro erros HTTP 500.

Os resultados permitem priorizar a investigação dos eventos suspeitos, mas não comprovam isoladamente uma invasão ou tentativa maliciosa.

A utilização de `grep`, `awk`, `sort`, `uniq` e `wc` facilita a automação de auditorias, identificação de falhas e elaboração de relatórios de segurança.


## Atividade 4 — Pesquisa Autônoma: Edição em Lote com Sed

### 1. Como utilizar sed -i para modificar configurações?

O `sed` (Stream Editor) é um utilitário Linux utilizado para processar e transformar textos automaticamente, realizando substituições sem a necessidade de abrir um editor interativo.

Para substituir a linha `PORT=8080` por `PORT=3000` diretamente no arquivo `backend/.env`, utilizaria:

```bash
sed -i 's/^PORT=8080$/PORT=3000/' backend/.env
```

**Explicação do comando:**

- `sed`: executa operações de transformação de texto.
- `-i`: modifica o arquivo original diretamente.
- `s/`: inicia uma operação de substituição.
- `^`: representa o início da linha.
- `PORT=8080`: conteúdo procurado.
- `$`: representa o final da linha.
- `PORT=3000`: novo conteúdo.
- `backend/.env`: arquivo que receberia a alteração.

### 2. Teste prático sem modificar o arquivo original

Executei:

```bash
printf 'PORT=8080\nMAX_REQUEST_LIMIT=100\n' | sed 's/^PORT=8080$/PORT=3000/'
```

Resultado:

```text
PORT=3000
MAX_REQUEST_LIMIT=100
```

Depois, confirmei que a configuração real permaneceu inalterada:

```bash
grep '^PORT=' backend/.env
```

Resultado:

```text
PORT=8080
```

O teste demonstrou que o comando realiza a substituição desejada sem modificar outras linhas.

### 3. Por que sed é preferível à edição manual em pipelines CI/CD?

O `sed` permite automatizar mudanças em arquivos de configuração de maneira rápida, padronizada e reproduzível.

Suas principais vantagens são:

- **Automação:** não exige interação humana.
- **Reprodutibilidade:** executa a mesma operação em diferentes ambientes.
- **Eficiência:** permite alterações por scripts.
- **Integração:** pode ser utilizado em pipelines CI/CD.
- **Padronização:** reduz diferenças causadas por alterações manuais.

Entretanto, é importante validar os resultados das substituições e manter backups ou mecanismos de reversão quando necessário.

**Conclusão:** o `sed` é uma ferramenta útil para automatizar alterações em arquivos de configuração. O teste comprovou seu funcionamento, mantendo a configuração original da aplicação preservada.

**Referência:** manual do GNU Sed — https://www.gnu.org/software/sed/manual/sed.html

## Atividade 5 — Experimentação com Inteligência Artificial

### 1. Consulta realizada à IA

Foi realizada uma consulta sobre os riscos de utilizar a permissão `chmod 777` em diretórios de upload de servidores web e sobre as configurações recomendadas de usuário, grupo e permissões.

### 2. Análise da recomendação técnica

A permissão `777` concede leitura, escrita e execução ao proprietário, ao grupo e aos demais usuários do sistema.

Em diretórios de upload, essa configuração aumenta a superfície de ataque, pois permite que qualquer usuário local com acesso ao caminho crie, remova ou substitua arquivos.

Caso a aplicação permita o envio de arquivos maliciosos e o servidor esteja configurado para interpretá-los como código, pode ocorrer execução remota de código (RCE).

Entretanto, a permissão `777` isoladamente não provoca RCE. A exploração depende de outras condições, como falhas de validação e configurações inseguras do servidor.

### 3. Configurações recomendadas

Uma configuração de segurança deve seguir o princípio do menor privilégio:

- Utilizar um usuário de serviço dedicado para a aplicação.
- Configurar um grupo contendo somente os processos autorizados.
- Aplicar `750` em diretórios privados quando apenas o proprietário precisa escrever e o grupo necessita ler e acessar.
- Utilizar `770` somente quando o grupo também precisar escrever.
- Aplicar `640` ou `600` em arquivos privados, conforme a necessidade de acesso.
- Armazenar uploads fora da raiz pública do servidor.
- Impedir a execução de scripts enviados por usuários.
- Validar extensões, conteúdo, tamanho e autorização dos uploads.

As permissões específicas devem ser adaptadas às necessidades da aplicação.

### 4. Conclusão crítica

A análise demonstrou que utilizar `chmod 777` para resolver problemas de acesso é uma prática insegura em ambientes de produção.

A solução adequada é configurar corretamente a propriedade dos arquivos, os grupos de acesso e as permissões necessárias para cada processo.

Também compreendi que as permissões do Linux representam apenas uma camada de proteção. A segurança de uploads exige validação dos arquivos, armazenamento apropriado e configuração segura do servidor web.

**Referências consultadas:**

- OWASP — File Upload Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
- Red Hat — Managing File System Permissions: https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/managing-file-system-permissions_configuring-basic-system-settings
