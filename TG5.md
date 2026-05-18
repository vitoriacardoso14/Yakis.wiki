# TG5 – Visão de Alto Nível (Diagrama de Componentes)

A visão de alto nível do Sistema de Gestão de Ocorrências foi elaborada utilizando o **Diagrama de Componentes**. Este artefato tem como objetivo representar a estrutura dos módulos do sistema e como eles interagem entre si, respeitando as responsabilidades e os princípios GRASP (como Alta Coesão e Baixo Acoplamento) definidos na TG4.
***

![Diagrama de Componentes](<img width="417" height="372" alt="Diagrama de controles drawio" src="https://github.com/user-attachments/assets/5e072553-01b5-4f00-9f7b-90cadb88fa32" />)
***

## Módulos do Sistema e Justificativas de Conexão

De acordo com o diagrama acima, o sistema foi modularizado para separar as responsabilidades. Abaixo estão descritos os motivos pelos quais cada componente está conectado ao outro.

### 1. Conexão: TelaRegistroOcorrencia (View) ➔ OcorrenciaController (Controlador)
A interface web (Front-end) se comunica com a API (Back-end) enviando os dados preenchidos pelo usuário.
* **Motivo da conexão:** Aplicar o padrão **Controlador** e o **Baixo Acoplamento**. A interface não deve assumir a responsabilidade de processar dados ou acessar o banco. Ela se conecta exclusivamente ao Controlador, que serve como a única porta de entrada para coordenar a execução do caso de uso.

### 2. Conexão: OcorrenciaController ➔ Ocorrencia (Model / Especialista)
Após receber a requisição, o Controlador aciona as classes de domínio do sistema para processar as regras de negócio.
* **Motivo da conexão:** Manter a **Alta Coesão**. O Controlador coordena o fluxo, mas delega a lógica de negócio e a instanciação dos dados para a classe `Ocorrencia` (aplicando os padrões **Criador** e **Especialista na Informação**).

### 3. Conexão: Ocorrencia (Model) ➔ RepositorioOcorrenciaModel (DAO)
Após a ocorrência ser processada e validada na camada de domínio, os dados precisam ser persistidos. 
* **Motivo da conexão:** Isolamento de responsabilidades. A camada de domínio contém as regras de negócio, mas não sabe como salvar isso fisicamente. Ela se conecta ao Repositório para que este assuma a responsabilidade exclusiva de preparar os dados para o salvamento.

### 4. Conexão: RepositorioOcorrenciaModel ➔ Banco de Dados
O módulo de repositório se conecta diretamente ao Sistema Gerenciador de Banco de Dados.
* **Motivo da conexão:** Centralizar todo o acesso a dados (consultas, inserções, atualizações). Isso evita que regras de banco de dados fiquem espalhadas pelo código, facilitando a manutenção futura do sistema.