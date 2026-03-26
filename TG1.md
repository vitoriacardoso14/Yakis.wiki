# TG1 – Sistema de Gestão de Ocorrências do Portal Acadêmico

---

# 1. Cenário de Negócio / Concepção

## 1.1 Problema ou oportunidade percebida

Atualmente, ocorrências no campus (problemas estruturais, falhas elétricas, questões administrativas, equipamentos danificados, entre outros) são registradas de maneira informal ou descentralizada.

Isso gera:

- Falta de controle e rastreabilidade  
- Dificuldade de acompanhamento  
- Lentidão na resolução  
- Falta de priorização adequada  
- Ausência de histórico estruturado  
- Comunicação ineficiente entre usuários e setores responsáveis  

---

## 1.2 Justificativa da demanda

A criação de um módulo integrado ao Portal Acadêmico permitirá que alunos e funcionários registrem e acompanhem ocorrências de forma centralizada, utilizando suas credenciais institucionais já existentes.

A solução proporcionará:

- Formalização dos registros  
- Classificação por categoria  
- Direcionamento automático para o setor responsável  
- Acompanhamento do status  
- Histórico completo das ações realizadas  

Com isso, haverá melhoria na gestão da infraestrutura e maior eficiência administrativa.

---

## 1.3 Descrição sucinta do produto de software

O produto será um **módulo integrado ao Portal Acadêmico da instituição**, permitindo que usuários autenticados registrem, acompanhem e consultem ocorrências dentro do campus.

O sistema permitirá:

- Registro de ocorrência com categoria, local e descrição  
- Geração automática de número de protocolo  
- Atualização de status pelo setor responsável  
- Registro da solução aplicada  
- Consulta ao histórico de ocorrências  

O módulo utilizará o sistema de autenticação já existente no Portal Acadêmico, não exigindo novo cadastro de usuários.

---

## 1.4 Clientes, usuários e envolvidos

### Clientes
- Administração da instituição  

### Usuários
- Alunos  
- Funcionários  
- Equipe Responsável (manutenção, infraestrutura, segurança)  

### Envolvidos / Impactados
- Comunidade acadêmica  
- Setores de infraestrutura  
- Equipe de Tecnologia da Informação  

---

## 1.5 Principais critérios de qualidade

### Usabilidade
Interface simples e intuitiva, integrada ao Portal Acadêmico.

### Confiabilidade
Registro seguro e consistente das ocorrências.

### Desempenho
Tempo de resposta adequado para cadastro e consulta.

### Segurança
Controle de acesso baseado nos perfis institucionais já autenticados pelo portal.

### Rastreabilidade
Histórico completo das alterações de status e ações realizadas.

### Integração
Compatibilidade com o sistema de autenticação institucional existente.

---

# 2. Modelo de Caso de Uso

## 2.1 Identificação dos Casos de Uso por Ator

### Aluno / Funcionário
- Registrar ocorrência  
- Consultar status da ocorrência  
- Anexar evidências  

### Equipe Responsável
- Visualizar ocorrências atribuídas  
- Atualizar status da ocorrência  
- Registrar solução aplicada  

---

## 2.2 Caso de Uso Crítico – Registrar Ocorrência

### Ator Principal
Aluno ou Funcionário

### Objetivo
Formalizar uma ocorrência no campus por meio do Portal Acadêmico.

### Pré-condição
Usuário autenticado no Portal Acadêmico.

### Pós-condição
Ocorrência registrada com status “Aberta” e número de protocolo gerado.

---

### Descrição

O usuário acessa o portal acadêmico e seleciona o módulo de gestão de ocorrências. O sistema apresenta as opções disponíveis e o usuário escolhe registrar uma nova ocorrência. O sistema exibe o formulário de cadastro e o usuário informa os dados necessários, como categoria, local e descrição. Em seguida, o usuário envia a solicitação e o sistema valida as informações, registra a ocorrência, gera um número de protocolo e apresenta a confirmação ao usuário.

---

### Fluxo Principal

1. O usuário acessa o portal acadêmico.
2. O usuário acessa o módulo de gestão de ocorrências.
3. O sistema apresenta as opções relacionadas às ocorrências.
4. O usuário seleciona a opção de registrar ocorrência.
5. O sistema exibe o formulário de cadastro.
6. O usuário preenche os dados da ocorrência (categoria, local e descrição).
7. O usuário envia a ocorrência.
8. O sistema valida os dados informados.
9. O sistema registra a ocorrência.
10. O sistema gera o número de protocolo.
11. O sistema apresenta a confirmação ao usuário.

---

### Fluxos Alternativos

### 3A – Consulta antes do registro
Na etapa 3, o usuário pode optar por consultar ocorrências já registradas antes de decidir criar uma nova. O sistema apresenta a lista de ocorrências existentes. Após a consulta, o usuário pode retornar e iniciar o registro de uma nova ocorrência.

### 6A – Registro com anexo
Durante o preenchimento do formulário, o usuário pode anexar arquivos (como imagens ou documentos) para complementar a ocorrência. O sistema associa o anexo ao registro.

---

# 2.3 Diagrama de Caso de Uso UML

## Atores
- Aluno
- Funcionário
- Equipe Responsável

## Casos de Uso
- Registrar ocorrência  
- Consultar status  
- Anexar evidências  
- Visualizar ocorrências
- Atualizar status  
- Registrar solução  

<img width="552" height="412" alt="TG1 drawio" src="https://github.com/user-attachments/assets/4b286305-c9f8-449c-888e-f00d5621bc4e" />

