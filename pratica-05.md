# Prática: Desafio Opcional 1 — Automação e Systemd

**Instituição:** UTFPR

**Disciplina:** Linux para Desenvolvedores e DevOps

**Data da prática:** 28/11/2026

**Projeto:** `app-producao`

## 1. Introdução

Neste desafio opcional, apliquei conceitos de automação de manutenção com Bash, agendamento de tarefas com Cron e supervisão de processos com Systemd. O objetivo foi enriquecer o projeto unificado das quatro etapas obrigatórias com práticas de confiabilidade, rastreabilidade e recuperação automática de serviços.

## 2. Auditoria inicial do ambiente

### Comandos executados

```bash
cd ~/app-producao
pwd
git status
git branch -vv
git log -5 --oneline
ls -lh pratica-*.md
ls -lh scripts/manutencao-logs.sh
cat -n scripts/manutencao-logs.sh
bash -n scripts/manutencao-logs.sh && echo "Sintaxe Bash válida"
ls -lah logs/
ls -lah backups/ 2>/dev/null || echo "Diretório backups ainda não existe"
cat .gitignore
command -v crontab
systemctl is-active cron
systemctl is-enabled cron
crontab -l
systemctl --version | head -n 1
systemctl status app-producao.service --no-pager
ss -tln | grep ':8080' || echo "Porta 8080 livre"
command -v python3
```

### Evidências observadas

| Verificação | Resultado inicial |
|---|---|
| Diretório | `/home/thiago/app-producao` |
| Branch | `main`, sincronizada com `origin/main` |
| Último commit | `5985184` — Etapa 4 |
| Relatórios | `pratica-01.md` a `pratica-04.md` presentes |
| Script de manutenção | 528 bytes, permissão 644, sintaxe válida |
| Logs | `access.log`, `error.log`, `api.log` e relatório de incidentes presentes |
| Backups | Diretório inexistente |
| Cron | `/usr/bin/crontab`, ativo e habilitado |
| Crontab do usuário | Inexistente antes da atividade |
| Systemd | 259 (259.9-0ubuntu0.1) |
| Unidade personalizada | Inexistente |
| Porta 8080 | Livre |
| Python | `/usr/bin/python3` |

O histórico Git apresentava os quatro commits anteriores: `97172b3`, `acd4a4f`, `c96e2e7` e `5985184`. O diretório de trabalho estava limpo.

## 3. Atividade 1 — Execução e auditoria do script de backup (Bash)

### 3.1. Inspeção do script original

O arquivo `scripts/manutencao-logs.sh` fornecido pela disciplina contém:

```bash
#!/usr/bin/env bash
# Script de manutencao e rotacao de logs
APP_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
LOGS_DIR="$APP_DIR/logs"
BACKUP_DIR="$APP_DIR/backups"
DATA_HORA=$(date +"%Y%m%d_%H%M%S")

mkdir -p "$BACKUP_DIR"
echo "[$(date)] Iniciando rotina de manutencao..." >> "$LOGS_DIR/manutencao.log"

if [ -f "$LOGS_DIR/access.log" ]; then
    cp "$LOGS_DIR/access.log" "$BACKUP_DIR/access_$DATA_HORA.log"
    echo "Backup de access.log gerado com sucesso: access_$DATA_HORA.log" >> "$LOGS_DIR/manutencao.log"
fi
```

A lógica original foi preservada. Apesar do comentário mencionar rotação, o script realiza uma cópia de segurança e não trunca nem remove o log original.

### 3.2. Preparação do ambiente

```bash
cd ~/app-producao
mkdir -p backups
if ! grep -Fxq '/backups/' .gitignore; then
  printf '\n# Backups locais de manutencao\n/backups/\n' >> .gitignore
fi
git check-ignore -v backups/
chmod +x scripts/manutencao-logs.sh
stat -c '%a %A %n' scripts/manutencao-logs.sh
bash -n scripts/manutencao-logs.sh && echo "Sintaxe Bash válida"
```

Evidências:

```text
.gitignore:14:/backups/    backups/
755 -rwxr-xr-x scripts/manutencao-logs.sh
Sintaxe Bash válida
```

A permissão 755 permite leitura, escrita e execução ao proprietário e leitura e execução ao grupo e aos demais usuários. A alteração foi registrada pelo Git como mudança de modo de `100644` para `100755`, sem modificação do conteúdo do script.

A regra `/backups/` foi acrescentada ao `.gitignore` para evitar o versionamento acidental das cópias de logs. Essa medida é complementar ao enunciado e não substitui permissões de acesso adequadas no sistema de arquivos.

### 3.3. Execução e validação de integridade

```bash
cd ~/app-producao
./scripts/manutencao-logs.sh
echo "Código de saída: $?"
ls -lh backups/
cat logs/manutencao.log
sha256sum logs/access.log backups/access_*.log
git status --short
git diff --summary
git diff --check
```

Evidências observadas:

```text
Código de saída: 0
total 4,0K
-rw-r--r-- 1 thiago thiago 2,2K Nov 28 16:26 access_20261128_162646.log
[sáb. 28 nov 2026 16:26:46 -03] Iniciando rotina de manutencao...
Backup de access.log gerado com sucesso: access_20261128_162646.log
```

```text
387739d5b22b2ad730d2e7e1f1198100c9ab8ad0ad54e846bc32cf4b91856d4d  logs/access.log
387739d5b22b2ad730d2e7e1f1198100c9ab8ad0ad54e846bc32cf4b91856d4d  backups/access_20261128_162646.log
```

Os hashes SHA256 idênticos demonstram que, no momento da verificação, a cópia possuía o mesmo conteúdo do arquivo original. O código de saída 0, a presença do backup e a comparação dos hashes sustentam a aprovação do teste.

### 3.4. Análise crítica

**Verificação da existência do log:** a expressão `[ -f "$LOGS_DIR/access.log" ]` verifica se o caminho corresponde a um arquivo regular. A cópia ocorre somente quando essa condição é verdadeira. O uso de aspas preserva caminhos contendo espaços.

**Interpolação da data e hora:** o comando `date +"%Y%m%d_%H%M%S"` gera uma sequência com ano, mês, dia, hora, minuto e segundo. A expansão de `$DATA_HORA` no nome do destino permite identificar a execução que produziu o backup. No teste, a sequência `20261128_162646` correspondeu a 28/11/2026 às 16:26:46. Nomes são distintos para execuções em segundos diferentes; duas execuções no mesmo segundo podem colidir.

**Registro da manutenção:** o redirecionamento `>>` acrescenta mensagens ao arquivo `logs/manutencao.log`, preservando o histórico. Isso permite acompanhar horários, investigar falhas e auditar a rotina sem depender de um terminal aberto.

**Portabilidade:** `BASH_SOURCE[0]`, `dirname`, `cd` e `pwd` permitem determinar o diretório do projeto a partir da localização do script. Assim, sua execução não depende do diretório corrente, o que facilita o agendamento no Cron.

**Limitações identificadas:** o script original não usa `set -e` nem verifica explicitamente o retorno de `cp` antes de registrar sucesso. Também não registra a ausência de `access.log`, não possui política de retenção e não impede execuções simultâneas. Em uma evolução futura, seria adequado tratar falhas explicitamente, definir permissões mais restritivas para logs sensíveis, implementar retenção e usar mecanismos de exclusão mútua. Essas mudanças não foram realizadas nesta prática.

## 4. Atividade 2 — Agendamento automático com o Cron

### 4.1. Configuração do agendamento

Executei `crontab -e`, selecionei o editor Nano (opção 1) e adicionei a expressão solicitada pela disciplina:

```cron
0 0 * * * $HOME/app-producao/scripts/manutencao-logs.sh
```

O Cron informou `crontab: installing new crontab` após salvar o arquivo.

### 4.2. Validação

```bash
cd ~/app-producao
crontab -l
systemctl is-active cron
systemctl is-enabled cron
sudo journalctl -u cron -n 20 --no-pager
git status --short
```

Evidências relevantes:

```text
0 0 * * * $HOME/app-producao/scripts/manutencao-logs.sh
active
enabled
```

Os registros do journal demonstraram atividade do daemon Cron, incluindo tarefas periódicas do sistema executadas pelo usuário root. Esses registros não comprovam a execução do novo agendamento do usuário. A primeira execução diária ainda não havia ocorrido no momento da prática.

### 4.3. Sintaxe dos cinco campos

| Campo | Intervalo habitual | Valor configurado | Significado |
|---|---|---|---|
| Minuto | 0–59 | `0` | Minuto zero |
| Hora | 0–23 | `0` | Meia-noite |
| Dia do mês | 1–31 | `*` | Qualquer dia |
| Mês | 1–12 | `*` | Qualquer mês |
| Dia da semana | 0–7 (0 e 7 = domingo) | `*` | Qualquer dia da semana |

A expressão executa a manutenção diariamente às 00:00, segundo o horário utilizado pelo daemon, desde que o computador esteja ligado e o serviço Cron esteja ativo. O Cron tradicional não recupera automaticamente todos os agendamentos perdidos quando a máquina está desligada.

### 4.4. Execução a cada 15 minutos em dias úteis

A expressão solicitada como exercício teórico é:

```cron
*/15 * * * 1-5 $HOME/app-producao/scripts/manutencao-logs.sh
```

O campo `*/15` seleciona os minutos 0, 15, 30 e 45 de cada hora. Os campos de hora, dia do mês e mês aceitam todos os valores, enquanto `1-5` limita a execução de segunda a sexta-feira. A expressão não exclui feriados. Não cadastrei esse segundo agendamento, pois a atividade requer apenas a rotina diária.

### 4.5. Reflexão operacional

O Cron executa tarefas com ambiente reduzido em relação a uma sessão interativa. Caminhos absolutos ou construídos a partir de `$HOME` ajudam a evitar dependências do diretório corrente. O script já mantém seu próprio log de manutenção; para uma evolução futura, também seria útil redirecionar STDOUT e STDERR para um arquivo de diagnóstico com `>> arquivo.log 2>&1`.

## 5. Atividade 3 — Unidade de serviço no Systemd

### 5.1. Criação da unidade

Criei o arquivo de configuração com:

```bash
sudo nano /etc/systemd/system/app-producao.service
```

Conteúdo completo da unidade instalada:

```ini
[Unit]
Description=Servidor HTTP App Producao - UTFPR
After=network.target

[Service]
Type=simple
User=thiago
Group=thiago
WorkingDirectory=/home/thiago/app-producao
ExecStart=/usr/bin/python3 -m http.server 8080 --bind 127.0.0.1 --directory backend
Restart=always
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

### 5.2. Fundamentação das diretivas

| Diretiva | Finalidade |
|---|---|
| `Description` | Identifica a unidade nos comandos administrativos e logs. |
| `After=network.target` | Define a ordenação após o target de rede, quando ambos são iniciados; não garante conectividade externa. |
| `Type=simple` | O processo iniciado por `ExecStart` é tratado como processo principal. |
| `User` e `Group` | Executam a aplicação com o usuário e grupo comuns, sem privilégios de root. |
| `WorkingDirectory` | Define o diretório de trabalho do processo. |
| `ExecStart` | Inicia o servidor HTTP Python na porta 8080, servindo o diretório `backend`. |
| `Restart=always` | Solicita reinicialização após o término do processo, inclusive saídas normais, respeitando paradas administrativas e limites do Systemd. |
| `RestartSec=5s` | Introduz um intervalo de cinco segundos antes de nova tentativa. |
| `WantedBy=multi-user.target` | Permite vincular o serviço ao target multiusuário quando habilitado. |

A opção `--bind 127.0.0.1` restringe o servidor à interface loopback. O servidor Python serve arquivos estáticos para fins acadêmicos; não executa a API Node.js nem constitui uma implantação de produção. A restrição a localhost reduz exposição na rede, mas não impede o acesso por outros processos locais a arquivos servidos. Por isso, arquivos confidenciais não devem ficar no diretório servido em uma implantação real.

### 5.3. Auditoria da unidade

```bash
cd ~/app-producao
sudo cat /etc/systemd/system/app-producao.service
sudo stat -c '%a %A %U:%G %n' /etc/systemd/system/app-producao.service
sudo systemd-analyze verify /etc/systemd/system/app-producao.service
ss -tln | grep ':8080' || echo "Porta 8080 livre"
git status --short
```

Evidências:

```text
644 -rw-r--r-- root:root /etc/systemd/system/app-producao.service
Porta 8080 livre
```

A validação não exibiu erros. A propriedade `root:root` e a permissão 644 permitem leitura da definição sem conceder escrita a usuários comuns.

### 5.4. Inicialização e validação HTTP

```bash
sudo systemctl daemon-reload
sudo systemctl start app-producao.service
sleep 2
systemctl status app-producao.service --no-pager
systemctl is-active app-producao.service
systemctl show app-producao.service \
  -p MainPID -p User -p Group -p Restart -p NRestarts -p ActiveState -p SubState
ss -tlnp | grep ':8080'
curl -I http://localhost:8080/api/server.js
check-api
sudo journalctl -u app-producao.service -n 30 --no-pager
systemctl is-enabled app-producao.service
git status --short
```

Evidências relevantes:

```text
ActiveState=active
SubState=running
Restart=always
MainPID=249614
NRestarts=0
User=thiago
Group=thiago
LISTEN 0 5 127.0.0.1:8080 0.0.0.0:* users:(("python3",pid=249614,fd=3))
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.14.4
Date: Sat, 28 Nov 2026 19:32:59 GMT
Content-type: text/javascript
Content-Length: 989
Last-Modified: Thu, 08 Oct 2026 22:51:17 GMT
```

O alias `check-api`, criado na Etapa 4, também retornou `HTTP/1.0 200 OK`. O serviço apresentou memória de 11,6 MiB e tempo acumulado de CPU de 50 ms na observação inicial. Esses valores são pontuais, não um benchmark de desempenho.

O journal registrou a inicialização às 16:32:57 e duas requisições HEAD bem-sucedidas às 16:32:59, para `/api/server.js` e `/`. A unidade ainda estava `disabled`, conforme planejado para esta fase de testes.

### 5.5. Teste complementar de recuperação automática

Para comprovar a política de reinicialização, simulei uma interrupção inesperada exclusivamente no processo principal do serviço acadêmico:

```bash
cd ~/app-producao
PID_ANTES=$(systemctl show app-producao.service -p MainPID --value)
echo "PID antes da falha: $PID_ANTES"
systemctl show app-producao.service -p NRestarts
sudo systemctl kill --kill-whom=main --signal=SIGKILL app-producao.service
sleep 7
PID_DEPOIS=$(systemctl show app-producao.service -p MainPID --value)
echo "PID depois da falha: $PID_DEPOIS"
systemctl show app-producao.service -p MainPID -p ActiveState -p SubState -p NRestarts
if [ "$PID_ANTES" != "$PID_DEPOIS" ] && [ "$PID_DEPOIS" -gt 0 ]; then
  echo "SUCESSO: processo substituido automaticamente"
else
  echo "ATENCAO: verificar recuperacao do servico"
fi
curl -I --max-time 5 http://localhost:8080/api/server.js
sudo journalctl -u app-producao.service -n 30 --no-pager
systemctl status app-producao.service --no-pager
```

Resultados observados:

| Indicador | Antes | Depois |
|---|---|---|
| PID | 249614 | 249758 |
| `NRestarts` | 0 | 1 |
| Estado | active | active |
| Subestado | running | running |
| HTTP | 200 OK | 200 OK |

Trechos relevantes do journal (horário local):

```text
16:33:45 app-producao.service: Sent signal SIGKILL to main process 249614 (python3) on client request.
16:33:45 app-producao.service: Main process exited, code=killed, status=9/KILL
16:33:45 app-producao.service: Failed with result 'signal'.
16:33:50 app-producao.service: Scheduled restart job, restart counter is at 1.
16:33:50 Started app-producao.service - Servidor HTTP App Producao - UTFPR.
16:33:52 python3[249758]: 127.0.0.1 - - [28/Nov/2026 16:33:52] "HEAD /api/server.js HTTP/1.1" 200 -
```

A reinicialização foi registrada cinco segundos após a interrupção, e a resposta HTTP foi verificada dois segundos depois. Não medi continuamente a disponibilidade durante esse intervalo; portanto, o teste não determina o tempo exato de indisponibilidade HTTP.

O `SIGKILL` foi escolhido para simular uma interrupção abrupta, sem permitir tratamento do sinal pelo processo. Diferentemente de `systemctl stop`, que representa uma parada administrativa intencional, a interrupção inesperada acionou a política `Restart=always`. Esse teste foi um complemento ao enunciado e não deve ser reproduzido indiscriminadamente em serviços de produção.

### 5.6. Habilitação na inicialização do Ubuntu

```bash
cd ~/app-producao
sudo systemctl enable app-producao.service
systemctl is-enabled app-producao.service
systemctl is-active app-producao.service
ls -l /etc/systemd/system/multi-user.target.wants/app-producao.service
systemctl status app-producao.service --no-pager
check-api
git status --short
```

Evidências:

```text
Created symlink '/etc/systemd/system/multi-user.target.wants/app-producao.service' → '/etc/systemd/system/app-producao.service'.
enabled
active
HTTP/1.0 200 OK
```

O link simbólico integra a unidade ao target multiusuário. O processo continuou em execução com PID 249758 e o serviço permaneceu disponível localmente. A habilitação foi comprovada, mas não realizei uma reinicialização real do computador.

### 5.7. Impacto de Restart=always

A política aumenta a resiliência ao recuperar automaticamente um processo encerrado. Ela não substitui a investigação de causas de falha, testes de saúde da aplicação, monitoramento ou alta disponibilidade. Uma aplicação travada que não termina pode não ser detectada apenas por essa política. Além disso, o Systemd pode limitar tentativas de reinicialização para evitar ciclos excessivos.

## 6. Atividade 4 — Experimentação com Inteligência Artificial

### 6.1. Prompt utilizado

> No Linux Ubuntu, qual é a diferença arquitetural entre agendar scripts periódicos via Cron e gerenciar processos contínuos via Systemd? Quando uma tarefa de backend deve ser um Cron job e quando deve ser um Systemd Service?

### 6.2. Síntese e reflexão

Após consultar a inteligência artificial, compreendi que a diferença arquitetural está principalmente no modelo de execução e no gerenciamento do ciclo de vida dos processos.

O Cron é destinado ao agendamento de tarefas periódicas, normalmente executadas em lote (batch), que possuem início, processamento e término definidos. É adequado para atividades como backups, manutenção de logs, geração de relatórios e sincronização periódica de dados. O agendador inicia a tarefa no horário definido, mas não oferece, por si só, supervisão contínua ou recuperação automática imediata do processo que falhou.

O Systemd permite gerenciar e supervisionar serviços persistentes, controlar dependências, centralizar registros e configurar políticas de recuperação automática. É indicado para aplicações que precisam permanecer disponíveis, como APIs REST, servidores web, bancos de dados e consumidores contínuos de filas.

| Aspecto | Cron job | Systemd service |
|---|---|---|
| Modelo típico | Lote (batch) | Processo persistente |
| Gatilho | Horário programado | Inicialização, dependência ou comando |
| Recuperação após falha | Não nativa | Configurável |
| Dependências | Limitadas | Gerenciadas por unidades |
| Logs | Redirecionamentos, e-mail e logs do daemon | Journal, conforme configuração |
| Exemplos | Backup e relatórios | API e consumidor de fila |

No projeto `app-producao`, utilizei o Cron para agendar a manutenção diária dos logs e o Systemd para supervisionar o servidor HTTP Python. Durante o teste de resiliência, o Systemd detectou a interrupção do processo e iniciou uma nova instância após cinco segundos. A mudança de PID, o incremento do contador de reinicializações e a resposta HTTP 200 OK comprovaram a recuperação.

As ferramentas são complementares. O Systemd também pode executar tarefas finitas, por exemplo com unidades `Type=oneshot` associadas a unidades `.timer`. Temporizadores de calendário podem recuperar determinados agendamentos perdidos com `Persistent=true`. Assim, a escolha não deve ser baseada apenas na duração da tarefa, mas também em necessidades de supervisão, dependências, rastreabilidade e recuperação.

## 7. Conclusão e validação do desafio

| Atividade | Evidência | Resultado |
|---|---|---|
| Backup com Bash | Arquivo de 2,2 KB e SHA256 idêntico ao original | Validada |
| Cron | Crontab diária cadastrada e daemon ativo/habilitado | Configuração validada; disparo agendado ainda não observado |
| Systemd | Serviço ativo, HTTP 200 OK, PID substituído e `NRestarts=1` | Validada |
| Inicialização automática | Unidade habilitada e link simbólico criado | Configuração validada; reboot não testado |
| Experimentação com IA | Prompt e síntese registrados | Concluída |

O desafio permitiu evoluir o projeto de uma execução manual para um ambiente com tarefas periódicas e supervisão de serviço. A integridade do backup e a recuperação após a falha foram efetivamente comprovadas.

As melhorias complementares ao enunciado foram a exclusão de backups no Git, a validação por SHA256, a execução HTTP restrita a localhost, o intervalo de reinicialização, o teste controlado de falha e a habilitação da unidade na inicialização.

No encerramento da coleta de evidências, as únicas alterações no Git eram:

```text
 M .gitignore
 M scripts/manutencao-logs.sh
```

A publicação deste relatório e dessas duas alterações será realizada após revisão e auditoria. O arquivo de unidade e a crontab foram instalados fora do repositório e estão reproduzidos neste documento para permitir a compreensão e reprodução da configuração. Logs e backups permanecem locais. Não foi realizado commit nem push deste desafio até o momento da elaboração do relatório.

## 8. Referências técnicas

Referências para consulta e aprofundamento dos conceitos utilizados:

- GNU Bash Reference Manual: https://www.gnu.org/software/bash/manual/bash.html
- Ubuntu Manpages — crontab(5): https://manpages.ubuntu.com/manpages/noble/en/man5/crontab.5.html
- Systemd — systemd.service: https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html
- Systemd — systemd.unit: https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html
- Systemd — systemctl: https://www.freedesktop.org/software/systemd/man/latest/systemctl.html
- Systemd — journalctl: https://www.freedesktop.org/software/systemd/man/latest/journalctl.html
- Systemd — systemd.timer: https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html
- Python — http.server: https://docs.python.org/3/library/http.server.html

Material de referência principal: enunciado do Desafio Opcional 1 da disciplina, script fornecido pela UTFPR, resultados reais do terminal e experimentação com inteligência artificial realizada em 28/11/2026.
