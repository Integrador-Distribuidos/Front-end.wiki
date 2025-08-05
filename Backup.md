<h1>Backup automático do banco de dados</h1>

<h2>Crie um arquivo <code>.bat</code> para realizar o backup do banco de dados:</h2>
<h3>Usuários</h3>
```
@echo off
REM Diretório onde salvará o backup (mesmo do script)
set BACKUP_DIR=%~dp0

REM retorna a data e hora local
for /f "tokens=2 delims==" %%I in ('"wmic os get localdatetime /value"') do set datetime=%%I
set DATE=%datetime:~0,4%-%datetime:~4,2%-%datetime:~6,2%
set TIME=%datetime:~8,2%-%datetime:~10,2%-%datetime:~12,2%

REM nome do arquivo
set FILENAME=%BACKUP_DIR%users_%DATE%_%TIME%.sql

REM Executa o pg_dump dentro do container Docker
docker exec -t users_service_local_postgres pg_dump -U postgres users > "%FILENAME%"

REM Remove backups antigos
forfiles /p "%BACKUP_DIR%" /s /m *.sql /d -5 /c "cmd /c del @path"

@echo Backup criado em: %FILENAME% >> "%BACKUP_DIR%backup.log"
```

<h3>Pagamentos</h3>
```
@echo off

REM === CONFIGURAÇÕES DO BANCO DE DADOS ===
set DB_NAME=pagamentos
set DB_USER=postgres
set CONTAINER_NAME=payments_service-db-1

REM === CONFIGURAR DIRETÓRIO DO BACKUP COMO A PASTA DO SCRIPT ===
set BACKUP_DIR=%~dp0

REM === PEGAR DATA E HORA ===
for /f "tokens=2 delims==" %%I in ('"wmic os get localdatetime /value"') do set datetime=%%I
set DATE=%datetime:~0,4%-%datetime:~4,2%-%datetime:~6,2%
set TIME=%datetime:~8,2%-%datetime:~10,2%-%datetime:~12,2%

REM === NOME DO ARQUIVO DE BACKUP ===
set FILENAME=%BACKUP_DIR%%DB_NAME%_%DATE%_%TIME%.sql

REM === EXECUTA O BACKUP DENTRO DO CONTÊINER ===
docker exec -t %CONTAINER_NAME% pg_dump -U %DB_USER% %DB_NAME% > "%FILENAME%"

REM === REMOVE BACKUPS ANTIGOS (5 DIAS) ===
forfiles /p "%BACKUP_DIR%" /s /m *.sql /d -5 /c "cmd /c del @path"

@echo Backup criado em: %FILENAME% >> "%BACKUP_DIR%backup.log"
```

<h3>Lojas e Estoques</h3>
```
@echo off

REM === CONFIGURAÇÕES DO BANCO DE DADOS ===
set DB_NAME=postgres
set DB_USER=postgres
set CONTAINER_NAME=stock

REM === CONFIGURAR DIRETÓRIO DO BACKUP COMO A PASTA DO SCRIPT ===
set BACKUP_DIR=%~dp0

REM === PEGAR DATA E HORA ===
for /f "tokens=2 delims==" %%I in ('"wmic os get localdatetime /value"') do set datetime=%%I
set DATE=%datetime:~0,4%-%datetime:~4,2%-%datetime:~6,2%
set TIME=%datetime:~8,2%-%datetime:~10,2%-%datetime:~12,2%

REM === NOME DO ARQUIVO DE BACKUP ===
set FILENAME=%BACKUP_DIR%%DB_NAME%_%DATE%_%TIME%.sql

REM === EXECUTA O BACKUP DENTRO DO CONTÊINER ===
docker exec -t %CONTAINER_NAME% pg_dump -U %DB_USER% %DB_NAME% > "%FILENAME%"

REM === REMOVE BACKUPS ANTIGOS (5 DIAS) ===
forfiles /p "%BACKUP_DIR%" /s /m *.sql /d -5 /c "cmd /c del @path"

@echo Backup criado em: %FILENAME% >> "%BACKUP_DIR%backup.log"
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

<h3>Comando para realizar o backup</h3>
<p>Usuários</p>
<p>docker exec -t users_service_local_postgres pg_dump -U postgres users > users_backup.sql</p>

<p>Pagamentos</p>
<p>docker exec -t payments_service-db-1 pg_dump -U postgres pagamentos > pagamentos_backup.sql</p>

<p>Lojas e Estoques</p>
<p>docker exec -t stock pg_dump -U postgres postgres > estoques_backup.sql</p>