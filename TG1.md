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

### Fluxo Principal

1. Usuário acessa o Portal Acadêmico.
2. Seleciona o módulo “Gestão de Ocorrências”.
3. Escolhe a opção “Registrar Ocorrência”.
4. O sistema apresenta formulário.
5. Usuário informa categoria, local e descrição.
6. Confirma envio.
7. O sistema valida os dados.
8. O sistema registra a ocorrência com status “Aberta”.
9. O sistema gera número de protocolo.
10. O sistema exibe confirmação ao usuário.

---

### Fluxos Alternativos

#### 5A – Dados incompletos
O sistema solicita o preenchimento dos campos obrigatórios.

#### 7A – Falha técnica
O sistema informa erro e solicita nova tentativa.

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
- Visualizar ocorrências atribuídas  
- Atualizar status  
- Registrar solução  

<img width="552" height="412" alt="TG1 drawio" src="https://github.com/user-attachments/assets/4b286305-c9f8-449c-888e-f00d5621bc4e" />

