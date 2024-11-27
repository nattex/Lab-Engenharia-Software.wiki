### Especificação do Projeto baseado nos modelos UML das visões da Arquitetura

## 1. Cenários de Negócio - Diagrama de Casos de Uso
***

![image](https://github.com/user-attachments/assets/5c75807b-7c5b-42f3-93af-2c3463ac5885)

## 2. Visão Lógia - Diagrama de Classes de Dominio 
***

![image](https://github.com/user-attachments/assets/5b657015-77b9-4515-b5bf-b798267116e5)

## Visão de desenvolvimento - Diagrama de Atividades
![image](https://github.com/user-attachments/assets/ebc8ee3d-8e16-4792-b8a0-336f09703a2b)

## Visão de desenvolvimento - Diagrama de Estados
![image](https://github.com/user-attachments/assets/b40cc72b-c2a8-4c87-9b00-aa91fd9cb233)

## Diagrama de sequencia

![image](https://github.com/user-attachments/assets/fd2e2477-0d33-4435-9992-c2368febbc09)

## Visão de Desenvolvimento - Diagrama de Pacotes 

![image](https://github.com/user-attachments/assets/7424b07b-8391-42f2-81f9-93868e199842)

## Visão de Processos - Diagrama de comunicação
![image](https://github.com/user-attachments/assets/45ec6fc6-c334-4b5c-a7fe-a6aaa0d16c48)


## Visão de Desenvolvimento -  Diagrama de Componentes
***
![image](https://github.com/user-attachments/assets/e8ed085a-ceec-48bd-a4ad-16e4fe4cb520)


## Visão Física - Diagrama de Deployment
***
![image](https://github.com/user-attachments/assets/1d4bc991-2168-4c1a-85e4-270a6d2e8682)


## Visão Física - Diagrama de Pipeline
***
![Pipeline](https://github.com/user-attachments/assets/546000e4-57e5-4521-92ca-26ae5bb44648)
Pipeline do Projeto:
1.	Controle de Versão (GitHub/GitLab)
○	Os repositórios do backend (Spring Boot) e frontend (Flask) estão no GitHub.
○	Cada commit no branch principal (main) dispara a pipeline.
________________________________________
2.	Integração Contínua (CI):
○	Testes automatizados são executados para validar alterações no código:
■	Backend (Spring Boot):
■	Build com Maven ou Gradle.
■	Testes unitários e de integração.
■	Frontend (Flask):
■	Testes de rota e validações básicas com frameworks como pytest.
○	Após a aprovação dos testes, os artefatos (como imagens Docker, se usadas) são gerados.
________________________________________
3.	Ambiente de Hospedagem (Render):
Banco de Dados:
○	Banco PostgreSQL configurado diretamente no Render.
○	As credenciais (host, porta, usuário e senha) são gerenciadas via variáveis de ambiente fornecidas pelo Render.
4.	Backend (Spring Boot):
○	O backend é hospedado como um serviço web no Render.
○	Pipeline do backend:
1.	Código é clonado do repositório.
2.	Dependências são instaladas (Maven/Gradle build).
3.	O aplicativo é iniciado e conectado ao banco PostgreSQL configurado.
4.	Variáveis de ambiente incluem:
■	DB_URL (URL do banco no Render)
■	DB_USERNAME (usuário)
■	DB_PASSWORD (senha)
5.	Frontend (Flask):
○	O frontend é hospedado como outro serviço web no Render.
○	Pipeline do frontend:
1.	Código é clonado do repositório.
2.	Dependências são instaladas (via pip e requirements.txt).
3.	O aplicativo Flask é iniciado e configurado para se comunicar com o backend.
________________________________________
4.	Comunicação entre Backend e Frontend:
○	O backend expõe uma API REST, e o Flask se comunica com ela por meio de chamadas HTTP.
○	URLs dos serviços são configuradas usando variáveis de ambiente no Render.
________________________________________
5.	Deploy Contínuo (CD):
○	Após os testes passarem, o Render faz o deploy automático das mudanças:
■	Atualiza os serviços do backend e frontend.
■	Sincroniza com o banco de dados, se necessário.
________________________________________
Fluxo Visual da Pipeline:
1.	GitHub/GitLab
→ Commit e push no branch principal.
2.	Render CI/CD
○	Serviço 1: Banco de Dados (PostgreSQL).
○	Serviço 2: Backend (Spring Boot).
○	Serviço 3: Frontend (Flask).
3.	Deploy Automático
○	Pipeline de teste → Deploy no ambiente do Render.




