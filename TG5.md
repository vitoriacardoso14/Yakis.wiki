# TG5 – Visão de Alto Nível (Diagrama de Componentes)

Para a elaboração da arquitetura de software do Sistema de Gestão de Ocorrências, optou-se por uma **visão de caixa-preta**, focada nos módulos macro de negócio. Este modelo abstrai os detalhes de implementação interna (como as camadas MVC ou Padrões GRASP específicos) para realçar a forma como os grandes subsistemas comunicam entre si através de interfaces fornecidas e requeridas (notação *Ball and Socket*).

<img width="417" height="372" alt="Diagrama de controles drawio" src="https://github.com/user-attachments/assets/e704b374-aa3b-4842-b1ce-616d726751ea" /> 

## Módulos do Sistema e Justificativas de Conexão

A modularização apresentada foi desenhada para garantir um sistema escalável, com alta coesão e baixo acoplamento entre as suas partes. Abaixo detalham-se os motivos para cada uma das conexões representadas no diagrama.

### 1. Conexões da Interface Web (Ponto de Entrada)

A **InterfaceWeb** atua como o ponto de interação com o utilizador (alunos e funcionários) e necessita de consumir os serviços de três módulos distintos para funcionar na sua totalidade:

* **InterfaceWeb ➔ Autenticador:** * **Motivo da conexão:** Antes de qualquer ação no portal, a interface necessita de validar a identidade do utilizador. Esta ligação permite que o *front-end* envie as credenciais para o módulo de autenticação, garantindo que o acesso é seguro e restrito a membros da comunidade académica.
* **InterfaceWeb ➔ GerenciadorOcorrencias:**
    * **Motivo da conexão:** É a ligação principal do fluxo de negócio. A interface submete os dados preenchidos nos formulários (como a categoria, a descrição e o local do problema) para que o gestor processe e registe a nova ocorrência, bem como consome os dados para listar o histórico no ecrã.
* **InterfaceWeb ➔ GerenciadorAnexos:**
    * **Motivo da conexão:** Para não sobrecarregar o tráfego da lógica principal de ocorrências, o envio (upload) de ficheiros de evidência (como fotografias ou documentos PDF) é feito diretamente da interface para um módulo especializado na gestão e receção de anexos.

### 2. Comunicação Interna de Negócio

* **GerenciadorOcorrencias ➔ GerenciadorAnexos:**
    * **Motivo da conexão:** Após a submissão de um formulário que contenha ficheiros, a ocorrência criada precisa de estar associada a essas evidências. O módulo de ocorrências comunica com o módulo de anexos para estabelecer a ligação (vínculo) lógica entre o registo do problema e os ficheiros enviados.

### 3. Conexões de Persistência (Base de Dados)

A camada de armazenamento foi unificada no componente **SGBD** (Sistema Gestor de Base de Dados), que é consumido pelos diversos módulos lógicos:

* **Autenticador ➔ SGBD:**
    * **Motivo da conexão:** O módulo de autenticação precisa de consultar as tabelas de utilizadores armazenadas na base de dados para verificar *hashes* de palavras-passe, validar perfis e resgatar o ID e o cargo do utilizador que está a iniciar a sessão.
* **GerenciadorOcorrencias ➔ SGBD:**
    * **Motivo da conexão:** Para garantir a persistência dos dados. O gestor necessita de executar comandos SQL para inserir novos registos de ocorrências, atualizar os seus estados (ex: "em resolução", "concluído") e consultar dados para apresentar listagens às equipas responsáveis.
* **GerenciadorAnexos ➔ SGBD:**
    * **Motivo da conexão:** O módulo de anexos não guarda o ficheiro físico na base de dados, mas utiliza o SGBD para guardar os **metadados** (o nome original do ficheiro, a sua extensão, o tamanho, a data de submissão e o caminho de localização).

### 4. Conexões de Armazenamento Físico

* **GerenciadorAnexos ➔ ServidorArquivos:**
    * **Motivo da conexão:** Trata-se de uma segregação de responsabilidades vital para o desempenho do sistema. Enquanto o SGBD lida com texto e dados estruturados, o módulo de anexos liga-se a um servidor de armazenamento físico (File System ou Cloud Storage) exclusivamente dedicado a guardar os ficheiros pesados (imagens, vídeos, documentos), assegurando uma arquitetura eficiente.