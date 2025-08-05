Backup automático do banco de dados
Crie um arquivo .bat para realizar o backup do banco de dados:
Usuários
bat
Copiar
Editar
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
Pagamentos
bat
Copiar
Editar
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
Lojas e Estoques
bat
Copiar
Editar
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
Configurar o Agendador de Tarefas (para cada serviço)
Clicar em Criar Tarefa Básica

Colocar o nome da Tarefa

Selecionar a opção Diariamente

Definir o dia de início, a hora em que o backup será feito e que ele seja repetido a cada dia

Marcar a opção Iniciar um Programa

Procurar e selecionar o script .bat do backup

Clicar no botão Concluir

Configuração adicional para notebooks
Clique com o botão direito na tarefa e selecione Propriedades

Vá para a aba Condições

Desmarque a opção “Iniciar a tarefa somente se o computador estiver ligado na rede elétrica”

Comando manual para realizar os backups
Usuários
bash
Copiar
Editar
docker exec -t users_service_local_postgres pg_dump -U postgres users > users_backup.sql
Pagamentos
bash
Copiar
Editar
docker exec -t payments_service-db-1 pg_dump -U postgres pagamentos > pagamentos_backup.sql
Lojas e Estoques
bash
Copiar
Editar
docker exec -t stock pg_dump -U postgres postgres > estoques_backup.sql