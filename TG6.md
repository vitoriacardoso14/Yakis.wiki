TG6 – Arquitetura do Sistema (Diagrama de Pacotes)
Para a estruturação do Sistema de Gestão de Ocorrências, adotou-se como base a Arquitetura em Camadas (Layered Architecture). Esse padrão arquitetural foi escolhido pois promove uma separação lógica e física das responsabilidades do sistema, garantindo os princípios de Alta Coesão e Baixo Acoplamento definidos na TG4. O diagrama abaixo ilustra o fluxo de dependências, que ocorre sempre das camadas superiores para as inferiores.

![Diagrama de Pacotes - Arquitetura em Camadas](URL_DA_SUA_IMAGEM_AQUI)

Descrição das Camadas e Módulos da Arquitetura
Camada de Apresentação (View)
Responsável por interagir diretamente com o usuário final (alunos e funcionários) e renderizar as interfaces visuais, englobando as telas prototipadas na TG2.

Módulo contido ➔ InterfaceSistema:
Motivo da alocação: Garantir que a interface fique isolada das regras de negócio. Ela se comunica exclusivamente com a Camada de Aplicação via requisições web para exibir dados e capturar entradas, mantendo o baixo acoplamento.

Camada de Aplicação (Controllers)
Atua como a ponte de comunicação e roteamento do sistema. Recebe as requisições da camada de apresentação, validando entradas e delegando tarefas, sem executar regras de negócio complexas.

Módulos contidos ➔ Autenticador, OcorrenciaController e AnexoController:
Motivo da alocação: Representam o padrão Controlador (GRASP). Servem como a porta de entrada do back-end, organizando o fluxo de dados e acionando os especialistas da Camada de Domínio para realizar o trabalho pesado.

Camada de Domínio (Models / Regras de Negócio)
É o núcleo central da aplicação. Contém os "Especialistas na Informação" e toda a lógica de negócio mapeada desde a TG1 (como o caso de uso crítico "Registrar Ocorrência").

Módulos contidos ➔ GerenciadorOcorrencias e GerenciadorAnexos:
Motivo da alocação: Manter a alta coesão. Aqui as regras do negócio são validadas de forma independente de como as informações entram (View) ou de como são salvas (Persistência). Para processar os dados, esta camada consome os serviços da camada inferior.

Camada de Persistência (DAOs)
Encapsula toda a lógica de acesso, manipulação e tradução de dados, isolando o restante do sistema da linguagem específica do banco de dados (como o SQL).

Módulos contidos ➔ OcorrenciaDAO e AnexoDAO:
Motivo da alocação: Isolar responsabilidades técnicas. Se o banco de dados mudar no futuro, apenas esta camada precisará ser ajustada. Ela recebe os objetos da Camada de Domínio e prepara os comandos (via JDBC/JPA) para a infraestrutura.

Infraestrutura e Armazenamento
A base física do sistema, responsável pela guarda real e persistente de todas as informações.

Módulos contidos ➔ SGBD e ServidorArquivos:
Motivo da alocação: Separar o armazenamento lógico do físico. O SGBD (Sistema Gerenciador de Banco de Dados) armazena as tabelas estruturadas, enquanto o ServidorArquivos gerencia o armazenamento bruto das evidências (imagens e PDFs), otimizando o desempenho geral.