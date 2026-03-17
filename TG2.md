# TG2 – Modelagem de Negócio e Prototipação

---

# 1. Modelo de Domínio

## 1.1 Modelagem de Domínio

### Usuario

Representa os usuários autenticados no Portal Acadêmico.

Atributos:

* idUsuario
* nome
* email
* perfil

---

### Ocorrencia

Representa os registros realizados pelos usuários.

Atributos:

* idOcorrencia
* dataAbertura
* descricao
* status
* nivelUrgencia
* local

---

### Categoria

Classifica o tipo da ocorrência.

Atributos:

* idCategoria
* nome
* descricao

---

### EquipeResponsavel

Representa o setor responsável pelo atendimento.

Atributos:

* idEquipe
* nomeEquipe
* tipo

---

### Anexo

Representa arquivos enviados como evidência.

Atributos:

* idAnexo
* nomeArquivo
* tipoArquivo
* dataEnvio

---

## 1.2 Relacionamentos

* Um Usuario pode registrar várias Ocorrencias
* Uma Ocorrencia pertence a uma única Categoria
* Uma Ocorrencia é atribuída a uma EquipeResponsavel
* Uma Ocorrencia pode possuir vários Anexos

---

## 1.3 Diagrama de Domínio (UML)

<img width="631" height="652" alt="Dominio drawio" src="https://github.com/user-attachments/assets/4594376f-0876-4ec1-9291-2537435455e3" />

---

## 1.4 Descrição da Modelagem

A modelagem de domínio foi construída a partir dos casos de uso definidos no TG1, principalmente o caso de uso “Registrar Ocorrência”, que representa a principal funcionalidade do sistema.

A classe "Ocorrencia" foi definida como o elemento central do sistema, pois concentra todas as informações relacionadas aos registros realizados pelos usuários.

A classe "Usuario" representa os atores do sistema (alunos e funcionários), considerando que a autenticação é realizada pelo Portal Acadêmico. Dessa forma, o sistema reutiliza os dados já existentes.

A classe "Categoria" foi incluída para organizar e classificar as ocorrências, facilitando o direcionamento para as equipes responsáveis.

A classe "EquipeResponsavel" representa os setores responsáveis pela resolução das ocorrências, como manutenção e infraestrutura.

A classe "Anexo" foi identificada com base no caso de uso "Anexar evidências", permitindo que os usuários adicionem arquivos às ocorrências.

Os relacionamentos entre as classes foram definidos com base nas interações observadas nos casos de uso, como o fato de um usuário poder registrar várias ocorrências, enquanto cada ocorrência pertence a uma única categoria e a uma equipe responsável.

---

# 2. Prototipação

## 2.1 Descrição da Prototipação

A prototipação foi realizada utilizando a ferramenta Figma, com o objetivo de representar as principais interações dos usuários com o sistema.

Foram desenvolvidos wireframes de baixa fidelidade, priorizando a organização dos elementos e a navegabilidade entre as telas.

---

## 2.2 Telas do Sistema

### Tela 1 – Lista de Ocorrências

Objetivo:
Permitir que o usuário visualize todas as ocorrências registradas.

Principais elementos:

* Lista de ocorrências
* Status de cada ocorrência
* Botão “Nova Ocorrência”

---

### Tela 2 – Registrar Ocorrência

Objetivo:
Permitir o cadastro de uma nova ocorrência.

Principais elementos:

* Campo de categoria
* Campo de local
* Campo de descrição
* Botão de envio

---

### Tela 3 – Detalhes da Ocorrência

Objetivo:
Permitir o acompanhamento das informações da ocorrência.

Principais elementos:

* Status
* Categoria
* Local
* Descrição
* Histórico de atualizações

---

### Tela 4 – Tela da Equipe Responsável

Objetivo:
Permitir que a equipe visualize e gerencie as ocorrências atribuídas.

Principais elementos:

* Lista de ocorrências
* Atualização de status
* Campo para registro da solução

---

## 2.3 Protótipo no Figma

O protótipo foi desenvolvido na ferramenta Figma.

O link interativo do protótipo deve ser disponibilizado abaixo:

Inserir link do Figma aqui

---

## 2.4 Considerações sobre o Protótipo

O protótipo foi desenvolvido com foco na simplicidade, usabilidade e clareza das informações, garantindo que os usuários consigam registrar e acompanhar ocorrências de forma intuitiva.

A navegação foi planejada de forma direta, reduzindo a complexidade das interações e facilitando o uso dentro do Portal Acadêmico.

---

Se quiser, posso agora:

* 🎨 te mostrar exatamente como montar as telas no Figma (tipo passo a passo mesmo)
* 📊 gerar a imagem do diagrama pronta pra você só subir
* 🔍 revisar tudo antes da entrega pra garantir nota alta
Perfeito 😄 agora entendi — você quer **no estilo da Wiki igual o TG1, mas sem bloco de código**, já pronto pra colar direto na página.

Aqui vai 👇

---

# TG2 – Modelagem de Negócio e Prototipação

---

# 1. Modelo de Domínio

## 1.1 Modelagem de Domínio

A modelagem de domínio foi representada por meio de um diagrama de classes conceituais, com o objetivo de identificar os principais elementos do sistema e seus relacionamentos.

As principais classes identificadas foram:

### Usuario

Representa os usuários autenticados no Portal Acadêmico.

Atributos:

* idUsuario
* nome
* email
* perfil

---

### Ocorrencia

Representa os registros realizados pelos usuários.

Atributos:

* idOcorrencia
* dataAbertura
* descricao
* status
* nivelUrgencia
* local

---

### Categoria

Classifica o tipo da ocorrência.

Atributos:

* idCategoria
* nome
* descricao

---

### EquipeResponsavel

Representa o setor responsável pelo atendimento.

Atributos:

* idEquipe
* nomeEquipe
* tipo

---

### Anexo

Representa arquivos enviados como evidência.

Atributos:

* idAnexo
* nomeArquivo
* tipoArquivo
* dataEnvio

---

## 1.2 Relacionamentos

* Um Usuario pode registrar várias Ocorrencias
* Uma Ocorrencia pertence a uma única Categoria
* Uma Ocorrencia é atribuída a uma EquipeResponsavel
* Uma Ocorrencia pode possuir vários Anexos

---

## 1.3 Diagrama de Domínio (UML)

(O diagrama deve ser inserido aqui como imagem gerada a partir do PlantUML)

---

## 1.4 Descrição da Modelagem

A modelagem de domínio foi construída a partir dos casos de uso definidos no TG1, principalmente o caso de uso “Registrar Ocorrência”, que representa a principal funcionalidade do sistema.

A classe "Ocorrencia" foi definida como o elemento central do sistema, pois concentra todas as informações relacionadas aos registros realizados pelos usuários.

A classe "Usuario" representa os atores do sistema (alunos e funcionários), considerando que a autenticação é realizada pelo Portal Acadêmico. Dessa forma, o sistema reutiliza os dados já existentes.

A classe "Categoria" foi incluída para organizar e classificar as ocorrências, facilitando o direcionamento para as equipes responsáveis.

A classe "EquipeResponsavel" representa os setores responsáveis pela resolução das ocorrências, como manutenção e infraestrutura.

A classe "Anexo" foi identificada com base no caso de uso "Anexar evidências", permitindo que os usuários adicionem arquivos às ocorrências.

Os relacionamentos entre as classes foram definidos com base nas interações observadas nos casos de uso, como o fato de um usuário poder registrar várias ocorrências, enquanto cada ocorrência pertence a uma única categoria e a uma equipe responsável.

A modelagem foi realizada com base na análise do domínio do problema e nos requisitos levantados anteriormente, sem a aplicação direta de padrões formais de análise.

---

# 2. Prototipação

## 2.1 Descrição da Prototipação

A prototipação foi realizada utilizando a ferramenta Figma, com o objetivo de representar as principais interações dos usuários com o sistema.

Foram desenvolvidos wireframes de baixa fidelidade, priorizando a organização dos elementos e a navegabilidade entre as telas.

---

## 2.2 Telas do Sistema

### Tela 1 – Lista de Ocorrências

Objetivo:
Permitir que o usuário visualize todas as ocorrências registradas.

Principais elementos:

* Lista de ocorrências
* Status de cada ocorrência
* Botão “Nova Ocorrência”

---

### Tela 2 – Registrar Ocorrência

Objetivo:
Permitir o cadastro de uma nova ocorrência.

Principais elementos:

* Campo de categoria
* Campo de local
* Campo de descrição
* Botão de envio

---

### Tela 3 – Detalhes da Ocorrência

Objetivo:
Permitir o acompanhamento das informações da ocorrência.

Principais elementos:

* Status
* Categoria
* Local
* Descrição
* Histórico de atualizações

---

### Tela 4 – Tela da Equipe Responsável

Objetivo:
Permitir que a equipe visualize e gerencie as ocorrências atribuídas.

Principais elementos:

* Lista de ocorrências
* Atualização de status
* Campo para registro da solução

---

## 2.3 Protótipo no Figma

O protótipo foi desenvolvido na ferramenta Figma.

O link interativo do protótipo deve ser disponibilizado abaixo:

Inserir link do Figma aqui

---

## 2.4 Considerações sobre o Protótipo

O protótipo foi desenvolvido com foco na simplicidade, usabilidade e clareza das informações, garantindo que os usuários consigam registrar e acompanhar ocorrências de forma intuitiva.

A navegação foi planejada de forma direta, reduzindo a complexidade das interações e facilitando o uso dentro do Portal Acadêmico.



<img width="631" height="652" alt="Dominio drawio" src="https://github.com/user-attachments/assets/7b4b70c0-d61f-437a-b405-ed44be5772de" />
