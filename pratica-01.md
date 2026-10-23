# Prática 01 — Estrutura de Servidor Web

## Atividade 1 — Navegação, Inspeção e Deploy Atômico

### 1. Diferença entre `ls` e `ls -la`

O comando `ls` lista os arquivos e diretórios visíveis no local em que estamos. Já o comando `ls -la` apresenta informações mais detalhadas, como permissões, proprietário, grupo, tamanho e data de modificação.

A opção `-a` também permite visualizar arquivos ocultos, que normalmente começam com um ponto, como o diretório `.git`, além das entradas `.` e `..`.

Durante a prática, utilizei esses comandos para inspecionar a estrutura do projeto e verificar os arquivos disponíveis.

### 2. O que o comando `ln -s` realizou?

Executei os comandos:

```bash
ln -s backend/api current-api
ls -l current-api
ls -l current-api/
```

O comando `ln -s` criou um link simbólico chamado `current-api`, apontando para o diretório `backend/api`.

Ao verificar o resultado, confirmei que o link foi criado corretamente e permitia acessar o arquivo `server.js` sem precisar entrar diretamente na pasta original.

Durante a experimentação, executei o comando novamente e acabei criando um link adicional dentro de `backend/api`. Identifiquei o problema com `ls -l` e corrigi utilizando:

```bash
unlink backend/api/api
```

Depois da correção, confirmei que o link principal continuava funcionando normalmente.

### 3. Por que os links simbólicos são importantes para deploys?

Os links simbólicos permitem manter uma referência para a versão ativa de uma aplicação sem duplicar seus arquivos.

Em um ambiente de produção, uma nova versão pode ser preparada e testada em outro diretório. Após a validação, é possível criar um novo link e substituir atomicamente a referência anterior.

Isso facilita atualizações e reversões de versões, reduzindo o risco de indisponibilidade durante a publicação.

Entretanto, o link simbólico sozinho não garante zero downtime, pois a aplicação e sua infraestrutura também precisam estar preparadas para manter o atendimento durante a troca de versão.


## Atividade 2 — Limpeza de Resíduos e Governança

### 1. Localização e remoção dos arquivos temporários

Primeiro, utilizei o comando `find` para localizar os arquivos temporários do projeto:

```bash
find . -type f -name "*.tmp" -print
```

Foram encontrados três arquivos: `backend/temp_debug.tmp`, `logs/cache_antigo.tmp` e `temp_build.tmp`.

Após conferir os resultados, removi os arquivos utilizando:

```bash
find . -type f -name "*.tmp" -delete
```

Executei novamente a busca e nenhum arquivo foi encontrado, confirmando que a limpeza funcionou.

### 2. Inicialização do ambiente

Comparei o arquivo de configuração existente com o modelo oficial:

```bash
cmp -s config/env.template backend/.env
echo $?
```

O resultado inicial foi `1`, indicando que os arquivos eram diferentes.

Para preservar a configuração anterior e inicializar o ambiente, executei:

```bash
cp -p backend/.env ~/.app-producao-env-original.bak
chmod 600 ~/.app-producao-env-original.bak
cp config/env.template backend/.env
chmod 600 backend/.env
```

Após a cópia, o comando `cmp` retornou `0`, confirmando que os conteúdos ficaram iguais.

### 3. Configuração do .gitignore

Criei o arquivo `.gitignore` na raiz do projeto com as regras:

```gitignore
*.tmp
logs/*.log
backend/.env
```

Essas regras evitam o versionamento de arquivos temporários, logs de execução e configurações sensíveis.

Validei a configuração usando `git check-ignore -v`, que confirmou que as regras funcionavam corretamente.


## Atividade 3 — Pesquisa Autônoma: Filtros de Tempo e Tamanho no Find

### 1. Como listar arquivos modificados nos últimos 7 dias?

Para localizar arquivos modificados recentemente dentro do diretório `logs/`, utilizei:

```bash
find logs/ -type f -mtime -7
```

O comando `find` realiza buscas em diretórios. O parâmetro `-type f` limita a pesquisa aos arquivos comuns, enquanto `-mtime -7` seleciona arquivos modificados há menos de sete períodos completos de 24 horas, considerando o arredondamento utilizado pelo `find`.

Durante o teste, nenhum arquivo foi encontrado com esse filtro.

### 2. Diferença entre `-mtime -7` e `-mtime +7`

O parâmetro `-mtime -7` identifica arquivos cuja última modificação ocorreu há menos de sete períodos completos de 24 horas.

Já `-mtime +7` identifica arquivos modificados há pelo menos oito dias completos.

Para testar, executei:

```bash
find logs/ -type f -mtime +7
```

O terminal encontrou:

- `logs/access.log`
- `logs/.gitkeep`
- `logs/error.log`

Isso demonstrou que os arquivos existentes na pasta `logs/` atendiam ao critério de arquivos mais antigos.

### 3. Como filtrar arquivos maiores que 10 MB?

Para localizar arquivos com tamanho superior a 10 MiB, utilizei:

```bash
find logs/ -type f -size +10M
```

O parâmetro `-size` permite aplicar filtros de tamanho. O sinal `+` indica que o tamanho deve ultrapassar o limite informado, e `M` representa unidades de 1.048.576 bytes (MiB).

Também combinei os filtros de tempo e tamanho:

```bash
find logs/ -type f -mtime -7 -size +10M
```

Essa combinação procura arquivos que atendem simultaneamente aos critérios de modificação recente e tamanho superior a 10 MiB.

Nos testes realizados, nenhum arquivo atendeu a essas condições.

### 4. Reflexão sobre a pesquisa

O comando `find` é importante para a administração de servidores Linux porque permite localizar arquivos usando diversos critérios, como nome, tipo, tamanho e data de modificação.

Esses recursos podem ser utilizados em rotinas de manutenção, monitoramento de logs, identificação de arquivos antigos e organização de espaços de armazenamento.

A pesquisa foi baseada nas opções documentadas no manual do GNU Findutils, que pode ser consultado pelo comando `man find`.
