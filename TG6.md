# TG6 – Arquitetura do Sistema (Diagrama de Pacotes)

Para a estruturação do **Sistema de Gestão de Ocorrências**, adotou-se como base a **Arquitetura em Camadas (Layered Architecture)**. Esse padrão arquitetural foi escolhido pois promove uma separação lógica e física das responsabilidades do sistema, garantindo os princípios de *Alta Coesão* e *Baixo Acoplamento* definidos na TG4. 

O diagrama abaixo ilustra o fluxo de dependências, que ocorre de forma unidirecional, sempre das camadas superiores para as inferiores.

---

## 🗺️ Diagrama de Pacotes (Arquitetura Lógica)

<p align="center">
  <img width="565" src="https://github.com/user-attachments/assets/c342b924-d5de-4bb1-a8ae-57cd2c73dda6" alt="Diagrama de Pacotes - Arquitetura em Camadas" />
</p>

---

## 🏛️ Descrição das Camadas e Módulos da Arquitetura

### 1. Camada de Apresentação
Responsável por interagir diretamente com o usuário final (alunos e funcionários) e renderizar as interfaces visuais, englobando as telas prototipadas na TG2.

* **Módulo contido:** `InterfaceSistema`
> **Motivo da alocação:** Garantir que a interface fique completamente isolada das regras de negócio. Ela se comunica exclusivamente com a Camada de Aplicação via requisições web para exibir dados e capturar entradas, mantendo o baixo acoplamento.

### 2. Camada de Aplicação
Atua como a ponte de comunicação e roteamento do sistema. Recebe as requisições da camada de apresentação, validando entradas e delegando tarefas, sem executar regras de negócio complexas.

* **Módulos contidos:** `Autenticador`, `OcorrenciaController` e `AnexoController`
> **Motivo da alocação:** Representam o padrão *Controlador (GRASP)*. Servem como a porta de entrada do back-end, organizando o fluxo de dados e acionando os especialistas da Camada de Domínio para realizar o processamento.

### 3. Camada de Negócio (Domínio)
É o núcleo central da aplicação. Contém os *Especialistas na Informação* e toda a lógica de negócio mapeada desde a TG1 (como o caso de uso crítico *"Registrar Ocorrência"*).

* **Módulos contidos:** `GerenciadorOcorrencias` e `GerenciadorAnexos`
> **Motivo da alocação:** Assegurar a *Alta Coesão*. Aqui as regras de negócio são validadas de forma independente de como as informações entram (Apresentação) ou de como são salvas (Persistência). Para processar e salvar os dados, esta camada consome os serviços da camada inferior.

### 4. Camada de Persistência
Encapsula toda a lógica de acesso, manipulação e tradução de dados, isolando o restante do sistema da linguagem e detalhes específicos do banco de dados (como o SQL).

* **Módulos contidos:** `OcorrenciaDAO` e `AnexoDAO`
> **Motivo da alocação:** Isolar responsabilidades técnicas. Se a tecnologia do banco de dados mudar no futuro, apenas esta camada precisará ser ajustada. Ela recebe os objetos da camada de Negócio e prepara as operações (via JDBC/JPA) para a infraestrutura.

### 5. Infraestrutura
A base física e de software externa do sistema, responsável pela guarda real, segura e permanente de todas as informações.

* **Módulos contidos:** `SGBD` e `ServidorArquivos`
> **Motivo da alocação:** Separar o armazenamento lógico do físico. O SGBD (Sistema Gerenciador de Banco de Dados) gerencia as tabelas estruturadas e relacionamentos, enquanto o Servidor de Arquivos gerencia o armazenamento bruto das evidências físicas (imagens e PDFs), otimizando o desempenho geral do sistema.

---

## 🧠 Racional da Escolha Arquitetural

A adoção deste modelo em camadas, estruturado estritamente segundo as diretrizes de design de software do material didático, garante que:
1. **Manutenibilidade:** Modificações na interface (como o uso do Next.js) ou na persistência de dados não quebram nem impactam as regras de negócio centrais.
2. **Independência Tecnológica:** O núcleo do sistema não conhece detalhes de infraestrutura (banco de dados ou sistemas de arquivos), facilitando testes unitários isolados e substituições futuras de componentes de infraestrutura.