# Prática 03 — Processos e Recursos do Servidor

**Disciplina:** Linux para Desenvolvedores e DevOps — UTFPR
**Ambiente:** Ubuntu Linux
**Projeto:** ~/app-producao
**Data:** 11/11/2026

---

## Atividade 1 — Execução em Background e Encerramento Gracioso

### Requisito 07 — Gerenciamento do ciclo de vida de processos

#### 1. Comandos executados

```bash
cd ~/app-producao
mkdir -p pids

python3 -m http.server 8080 --directory backend > logs/api.log 2>&1 &

echo $! > pids/api.pid

cat pids/api.pid

ps aux | grep "http.server 8080" | grep -v grep

ss -ltnp '( sport = :8080 )'

curl -I --max-time 5 http://127.0.0.1:8080/

kill -15 "$(cat pids/api.pid)"

sleep 2

ps -p "$(cat pids/api.pid)" -o pid,stat,cmd

ss -ltnp '( sport = :8080 )'
```

#### 2. Evidências da execução

- Processo executado: python3 -m http.server
- PID registrado: 48958
- Porta utilizada: TCP 8080
- Estado da porta durante a execução: LISTEN
- Endereço de escuta: 0.0.0.0:8080
- Resposta HTTP: 200 OK
- Encerramento: SIGTERM (kill -15)
- Resultado: processo finalizado e porta 8080 liberada.

#### 3. Análise crítica

**O que fazem os operadores & e > logs/api.log 2>&1?**

O operador `&` executa o comando em segundo plano, permitindo que o terminal continue disponível para outras operações.

O operador `>` redireciona a saída padrão (stdout) para o arquivo `logs/api.log`, substituindo seu conteúdo anterior.

A expressão `2>&1` direciona a saída de erros (stderr) para o mesmo destino da saída padrão. Assim, mensagens normais e erros ficam registrados no arquivo de log.

**O que a variável especial $! captura?**

A variável `$!` armazena o PID do último processo iniciado em segundo plano pelo shell.

Na execução realizada, o PID foi `48958`. Esse identificador foi gravado em `pids/api.pid` para permitir o gerenciamento posterior do processo.

**Qual é a diferença entre SIGTERM e SIGKILL?**

O sinal SIGTERM (15) solicita que o processo finalize sua execução. A aplicação pode tratar esse sinal para encerrar suas atividades de maneira organizada, fechando conexões, liberando recursos e concluindo operações pendentes.

O sinal SIGKILL (9) força o encerramento imediato pelo kernel. O processo não pode capturar, ignorar ou tratar esse sinal.

Na administração de servidores web, iniciar o encerramento com SIGKILL é uma prática inadequada porque impede a aplicação de executar rotinas de limpeza, podendo interromper requisições, operações de escrita e transações em andamento.

Por isso, deve-se priorizar SIGTERM e reservar SIGKILL para situações em que o processo não responde aos mecanismos normais de encerramento.

#### 4. Resultado e reflexão

O servidor Python foi iniciado em segundo plano, recebeu o PID 48958 e respondeu com HTTP 200 OK na porta TCP 8080.

Após o envio de SIGTERM, o processo deixou de aparecer na consulta `ps` e a porta 8080 deixou de apresentar um processo em estado LISTEN.

A prática demonstrou como iniciar, identificar, monitorar e encerrar processos Linux.

O teste confirmou o encerramento do processo e a liberação da porta, mas não avaliou rotinas internas de limpeza de conexões ou transações.

**Status do Requisito 07:** Concluído.

---

## Atividade 2 — Diagnóstico de Hardware e Portas de Rede

### Requisito 08 — Checklist de prontidão operacional

#### 1. Auditoria de memória RAM

**Comandos utilizados:**

```bash
free -h

grep -E 'MemTotal|MemFree|MemAvailable|Buffers|Cached|SwapTotal|SwapFree' /proc/meminfo
```

**Resultados obtidos:**

| Métrica | Valor |
|---|---|
| Memória RAM total | 14 GiB |
| Memória utilizada | 5,5 GiB |
| Memória livre | 961 MiB |
| Buffers/cache | 8,9 GiB |
| Memória disponível | 8,7 GiB |
| Swap total | 4,0 GiB |
| Swap utilizada | 312 KiB |

**Análise e interpretação:**

O Linux utiliza parte da memória RAM para armazenar buffers e dados em cache, melhorando o desempenho das operações de leitura e escrita.

A coluna `used` representa a memória utilizada após descontar componentes recuperáveis de buffers/cache. Ela não corresponde exatamente à soma da memória residente dos processos.

A coluna `free` indica a quantidade de memória completamente desocupada, enquanto `available` estima quanto pode ser disponibilizado para novas aplicações sem necessidade de utilizar swap.

No ambiente analisado, aproximadamente 8,7 GiB de RAM estavam disponíveis, representando cerca de 62% da memória total.

A swap apresentou utilização praticamente nula, com apenas 312 KiB utilizados.

**Conclusão:** no momento da auditoria, o servidor apresentou disponibilidade confortável de memória RAM, sem indicação de pressão significativa de memória.

#### 2. Auditoria de armazenamento

**Comandos utilizados:**

```bash
df -h /
df -hT /
```

**Resultados obtidos:**

| Métrica | Valor |
|---|---|
| Dispositivo | /dev/nvme0n1p2 |
| Sistema de arquivos | ext4 |
| Capacidade total | 233G |
| Espaço utilizado | 58G |
| Espaço disponível | 164G |
| Percentual utilizado | 27% |
| Ponto de montagem | / |

**Análise e interpretação:**

O comando `df -h /` apresenta as informações de armazenamento da partição que contém o diretório raiz do sistema Linux.

A opção `-h` exibe os valores em unidades legíveis para humanos.

O comando `df -hT /` acrescenta a identificação do tipo de sistema de arquivos, que neste ambiente é ext4.

A partição analisada apresentou 233G de capacidade total, 58G utilizados e 164G disponíveis, com utilização de 27%.

A diferença entre os valores totais, utilizados e disponíveis pode decorrer de blocos reservados pelo sistema de arquivos e arredondamentos.

**Conclusão:** o armazenamento apresenta baixa ocupação e espaço disponível suficiente para as necessidades atuais da prática.

O monitoramento periódico continua necessário para evitar crescimento excessivo de logs, arquivos temporários e outros dados da aplicação.

#### 3. Auditoria de portas ocupadas

**Objetivo:** identificar o processo responsável pela porta TCP 8080 e comprovar seu encerramento.

**Comandos utilizados:**

```bash
ss -ltnp '( sport = :8080 )'

python3 -m http.server 8080 --directory backend > logs/api.log 2>&1 &

echo $! > pids/api.pid

sleep 2

cat pids/api.pid

ss -ltnp '( sport = :8080 )'

ps -p "$(cat pids/api.pid)" -o pid,ppid,user,stat,cmd

curl -I --max-time 5 http://127.0.0.1:8080/

kill -15 "$(cat pids/api.pid)"

sleep 2

ps -p "$(cat pids/api.pid)" -o pid,stat,cmd

ss -ltnp '( sport = :8080 )'
```

**Resultados obtidos:**

| Métrica | Resultado |
|---|---|
| Processo | python3 |
| PID | 51472 |
| Usuário | thiago |
| Porta | TCP 8080 |
| Estado durante a execução | LISTEN |
| Endereço de escuta | 0.0.0.0:8080 |
| Descritor de arquivo | fd=3 |
| Resposta HTTP | 200 OK |
| Sinal de encerramento | SIGTERM (15) |
| Estado após encerramento | Processo encerrado e porta liberada |

**Análise técnica:**

O comando `ss -ltnp` permite identificar sockets TCP em estado LISTEN e, quando há permissões suficientes, os processos associados.

A opção `-l` restringe a exibição aos sockets em escuta, `-t` seleciona TCP, `-n` apresenta endereços e portas numericamente e `-p` mostra os processos associados.

O resultado confirmou que o processo Python com PID 51472 estava escutando na porta TCP 8080, vinculado ao endereço 0.0.0.0.

Esse endereço indica que o servidor estava escutando em todas as interfaces IPv4 disponíveis.

A requisição HTTP local retornou 200 OK, comprovando que o servidor estava respondendo.

Após o envio de SIGTERM, o processo deixou de aparecer na listagem do `ps` e a porta 8080 deixou de apresentar um socket em estado LISTEN.

**Conclusão:** foi possível identificar exatamente o processo responsável pela porta de rede, verificar seu funcionamento e comprovar a liberação da porta após o encerramento.

**Status da Atividade 2:** Concluída.

---

## Atividade 3 — Pesquisa Autônoma: Métricas de Memória no Top/Htop

### Requisito 08 — Análise de memória virtual e física

#### 1. Pesquisa e comandos utilizados

A pesquisa foi realizada utilizando a documentação local do comando `top`, a versão instalada do `htop` e a inspeção de processos no Ubuntu.

```bash
top -b -n 1 | head -n 12

htop --version

man top | col -b | grep -A 8 -E 'VIRT.*Virtual Memory Size|RES.*Resident Memory Size|SHR.*Shared Memory Size' | head -n 45

ps -eo pid,comm,vsz,rss --sort=-rss | head -n 12
```

O ambiente possui o htop 3.4.1.

#### 2. Diferenças entre VIRT, RES e SHR

**VIRT — Virtual Memory Size**

Representa o tamanho total do espaço de memória virtual mapeado para o processo.

Inclui código, dados, bibliotecas compartilhadas, regiões de memória mapeadas, páginas que podem estar em swap e páginas que ainda não estão carregadas na memória física.

Um valor elevado de VIRT não significa necessariamente que o processo esteja consumindo a mesma quantidade de memória RAM.

**RES — Resident Memory Size**

Representa a quantidade de memória física residente do processo, isto é, páginas atualmente presentes na RAM.

Inclui páginas privadas e compartilhadas residentes.

É a melhor referência entre as três métricas para estimar a utilização de memória física de um processo.

Entretanto, pode incluir páginas também contabilizadas em outros processos devido ao compartilhamento de memória.

**SHR — Shared Memory Size**

Representa a parcela da memória residente que pode ser compartilhada com outros processos.

Inclui páginas compartilhadas e determinadas páginas de arquivos mapeados, como bibliotecas.

Não significa obrigatoriamente que todas essas páginas estejam sendo efetivamente utilizadas por outros processos naquele momento.

SHR é uma parcela de RES e não deve ser somada novamente a ela.

#### 3. Evidências práticas

Durante a execução do comando top, o próprio processo apresentou:

| Métrica | Valor |
|---|---|
| PID | 52651 |
| VIRT | 11376 KiB |
| RES | 6540 KiB |
| SHR | 4364 KiB |

Esses valores demonstram que o espaço virtual associado ao processo é maior do que sua memória física residente.

Também foi executado o comando `ps` para verificar VSZ e RSS de outros processos.

O monitoramento apresentou 335 processos, CPU aproximadamente 93,6% ociosa e ausência de processos zumbis no instante da coleta.

#### 4. Qual métrica utilizar para monitorar uma aplicação web?

Entre VIRT, RES e SHR, a métrica RES é a mais adequada para estimar a quantidade de memória física ocupada por um processo Node.js ou Python.

VIRT pode incluir grandes regiões virtuais que não estão efetivamente residentes na RAM.

SHR representa apenas uma parcela potencialmente compartilhável da memória residente.

Para análises mais precisas, a métrica PSS (Proportional Set Size) pode ser consultada, pois distribui proporcionalmente a memória compartilhada entre os processos envolvidos.

#### 5. Conclusão

O estudo demonstrou que memória virtual reservada ou mapeada não equivale necessariamente à memória física consumida.

O acompanhamento de RES é útil para investigar o consumo de RAM, enquanto a análise de PSS pode complementar o diagnóstico em ambientes com muitos processos compartilhando bibliotecas e páginas de memória.

**Status da Atividade 3:** Concluída.

### Referências da pesquisa

- Manual local do Linux: `man top`.
- Manual do htop: `man htop`.
- Documentação do procps-ng: https://man7.org/linux/man-pages/man1/top.1.html

---

## Atividade 4 — Experimentação com Inteligência Artificial

### 1. Prompt utilizado

> No Linux Ubuntu, por que processos que são encerrados abruptamente com kill -9 podem deixar portas TCP presas em estado TIME_WAIT ou conexões de banco de dados órfãs? Como uma aplicação Node.js ou Python deve tratar o sinal SIGTERM para realizar um encerramento gracioso (Graceful Shutdown)?

### 2. Análise da resposta da inteligência artificial

**SIGTERM versus SIGKILL**

O SIGTERM (15) permite que a aplicação implemente procedimentos de encerramento, enquanto o SIGKILL (9) força a finalização sem permitir que ela execute suas rotinas de limpeza.

Utilizar SIGKILL diretamente pode interromper requisições HTTP, operações de escrita, tarefas em andamento e transações de banco de dados.

**Estado TCP TIME_WAIT**

O estado TIME_WAIT faz parte do funcionamento normal do protocolo TCP e ocorre em determinadas sequências de encerramento de conexões, especialmente no lado que realiza o fechamento ativo.

O comando kill -9 não causa automaticamente o estado TIME_WAIT.

Mesmo depois de um processo ser encerrado, algumas conexões TCP podem permanecer temporariamente sob gerenciamento do kernel.

TIME_WAIT não significa necessariamente que a porta do servidor continue ocupada por um processo em estado LISTEN.

**Conexões de banco de dados**

Quando uma aplicação é encerrada abruptamente, o sistema operacional libera os recursos locais associados ao processo.

Entretanto, o banco de dados pode precisar detectar a desconexão, desfazer transações incompletas e liberar recursos associados às sessões.

Dependendo da arquitetura, operações externas, locks distribuídos ou tarefas iniciadas pela aplicação podem exigir mecanismos adicionais de recuperação.

**Graceful Shutdown em Node.js**

Uma aplicação Node.js pode utilizar process.on('SIGTERM', ...) para iniciar o encerramento controlado.

O servidor HTTP pode utilizar server.close() para parar de aceitar novas conexões e permitir a conclusão das requisições existentes, conforme o comportamento da versão do Node.js.

Depois, a aplicação deve encerrar conexões com bancos de dados, consumidores de filas e outros recursos.

Também é recomendado implementar um prazo máximo para o encerramento.

**Graceful Shutdown em Python**

Uma aplicação Python pode utilizar o módulo signal para registrar o tratamento do SIGTERM.

Em servidores baseados em socketserver, os métodos shutdown() e server_close() permitem interromper o atendimento e liberar recursos.

O método shutdown() deve ser chamado a partir de outra thread enquanto serve_forever() está em execução, evitando deadlock.

O encerramento deve considerar requisições em andamento e conexões externas.

### 3. Principais aprendizados

1. SIGTERM deve ser priorizado para solicitar o encerramento de serviços.
2. SIGKILL deve ser reservado para situações em que o encerramento normal não funciona.
3. TIME_WAIT é um estado do protocolo TCP e não um efeito automático de kill -9.
4. O kernel libera recursos locais do processo, mas sistemas externos podem precisar de mecanismos de recuperação.
5. Aplicações web devem tratar SIGTERM, parar de receber novas requisições e liberar recursos.
6. Um graceful shutdown confiável deve possuir limites de tempo e tratamento de falhas.

### 4. Reflexão final

A atividade demonstrou que administrar processos não significa apenas iniciá-los ou encerrá-los.

Em ambientes de produção, é necessário considerar conexões ativas, integridade dos dados, transações pendentes e disponibilidade dos serviços.

O encerramento gracioso reduz riscos operacionais e contribui para a confiabilidade das aplicações.

### Referências técnicas

- Linux signal(7): https://man7.org/linux/man-pages/man7/signal.7.html
- TCP RFC 9293: https://www.rfc-editor.org/rfc/rfc9293.html
- Node.js HTTP: https://nodejs.org/api/http.html
- Python signal: https://docs.python.org/3/library/signal.html
- Python socketserver: https://docs.python.org/3/library/socketserver.html

**Status da Atividade 4:** Concluída.
