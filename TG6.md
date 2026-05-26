# TG6 – Arquitetura do Sistema (Diagrama de Pacotes)

Para a estruturação do Sistema de Gestão de Ocorrências, adotou-se como base a **Arquitetura em Camadas (Layered Architecture)**. Esse padrão arquitetural foi escolhido pois promove uma separação lógica e física das responsabilidades do sistema, garantindo os princípios de Alta Coesão e Baixo Acoplamento definidos na TG4.

Abaixo, o **Diagrama de Pacotes** ilustra como os componentes do sistema estão agrupados em suas respectivas camadas hierárquicas, definindo o fluxo permitido de dependências (sempre das camadas superiores para as inferiores).

***

![Diagrama de Pacotes - Arquitetura em Camadas](URL_DA_SUA_IMAGEM_AQUI)

***

## Descrição das Camadas e Módulos

### 1. Camada de Apresentação (View)
Responsável por interagir diretamente com o usuário final (alunos e funcionários) e renderizar as interfaces visuais.
* **Módulo contido:** `InterfaceSistema` (Engloba as telas prototipadas na TG2). 
* **Dependências:** Comunica-se exclusivamente com a Camada de Aplicação via requisições web para exibir dados e capturar entradas.

### 2. Camada de Aplicação (Controllers)
Atua como a ponte de comunicação e roteamento do sistema. Recebe as requisições da camada de apresentação, mas não executa regras de negócio; sua função é delegar as tarefas.
* **Módulos contidos:** `Autenticador`, `OcorrenciaController`, `AnexoController`.
* **Dependências:** Aciona diretamente as classes de domínio responsáveis pelo processamento inteligente da requisição.

### 3. Camada de Domínio (Models / Regras de Negócio)
É o núcleo da aplicação. Contém os "Especialistas na Informação" e toda a lógica de negócio mapeada desde a TG1 (como o caso de uso crítico "Registrar Ocorrência").
* **Módulos contidos:** `GerenciadorOcorrencias` e `GerenciadorAnexos`.
* **Dependências:** Para que as regras sejam validadas e os registros salvos, esta camada depende exclusivamente da Camada de Persistência.

### 4. Camada de Persistência (DAOs)
Encapsula toda a lógica de acesso, manipulação e tradução de dados, isolando o restante do sistema da linguagem específica do banco de dados (SQL).
* **Módulos contidos:** `OcorrenciaDAO` e `AnexoDAO`.
* **Dependências:** Comunica-se com a infraestrutura final de armazenamento para executar as transações.

### 5. Infraestrutura e Armazenamento
A base do sistema, responsável pela guarda física e persistente das informações.
* **Módulos contidos:** `SGBD` (Sistema Gerenciador de Banco de Dados Relacional) para dados estruturados e `ServidorArquivos` para o armazenamento dos anexos e evidências.