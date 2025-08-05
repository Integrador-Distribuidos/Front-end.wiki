<h1>Backup automático do banco de dados</h1>
<h3>Configurar e Criar o Script(para cada serviço)</h3>

```bat
@echo off
REM === CONFIGURAÇÕES DO BANCO DE DADOS ===
REM Preencha as variáveis abaixo antes de executar o script

REM Nome do banco de dados que deseja fazer backup (ex: users, pagamentos, postgres)
set DB_NAME=

REM Usuário do banco de dados (ex: postgres)
set DB_USER=

REM Nome do container Docker onde o PostgreSQL está rodando
REM Exemplo: users_service_local_postgres, payments_service-db-1, stock
set CONTAINER_NAME=

REM Diretório onde o backup será salvo (default: pasta do script)
set BACKUP_DIR=%~dp0

REM Obtém data e hora para colocar no nome do arquivo
for /f "tokens=2 delims==" %%I in ('"wmic os get localdatetime /value"') do set datetime=%%I
set DATE=%datetime:~0,4%-%datetime:~4,2%-%datetime:~6,2%
set TIME=%datetime:~8,2%-%datetime:~10,2%-%datetime:~12,2%

REM Nome do arquivo de backup gerado
set FILENAME=%BACKUP_DIR%%DB_NAME%_%DATE%_%TIME%.sql

REM Executa o pg_dump dentro do container Docker e salva o backup
docker exec -t %CONTAINER_NAME% pg_dump -U %DB_USER% %DB_NAME% > "%FILENAME%"

REM Remove arquivos .sql com mais de 5 dias no diretório de backup
forfiles /p "%BACKUP_DIR%" /s /m *.sql /d -5 /c "cmd /c del @path"

REM Log da criação do backup
@echo Backup criado em: %FILENAME% >> "%BACKUP_DIR%backup.log"

echo Backup concluído: %FILENAME%
pause

```

<h3>Configurar o Agendador de Tarefas(para cada serviço)</h3>
<OL>
<LI>Clicar em Criar Tarefa Básica;</LI>
<LI>Colocar o nome da Tarefa;</LI>
<LI>Selecionar a Opção Diariamente;</LI>
<LI>Definir o Dia de início, a hora em que o backup será feito e a cada dia que a
ação será realizada;</LI>
<LI>Marcar a opção Iniciar um Programa;</LI>
<LI>Procurar e selecionar o Script do backup;</LI>
<LI>Clicar no botão Concluir.</LI>
</OL>

<h3>Configuração Adicional caso use Notebook</h3>
<OL>
<LI>Clicar com o botão direito na tarefa e em seguida Propriedades;</LI>
<LI>Ir para a aba Condições;</LI>
<LI>Desmarcar a opção “Iniciar a tarefa somente se o computador estiver ligado na
rede elétrica".
</OL>