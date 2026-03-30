# Especificação Suplementar  

---

## Histórico de Revisões  

| Versão | Data       | Descrição                                             | Autor          |
|--------|------------|------------------------------------------------------|----------------|
| 1.0    | 29/03/2026 | Primeira minuta. A ser refinada, principalmente durante a elaboração.| Grupo Yakis    |

---

## Introdução  

Este documento é o repositório de todos os requisitos do Sistema de Gestão de Ocorrências do Portal Acadêmico que não foram detalhados nos casos de uso.  

O sistema tem como objetivo permitir o registro, acompanhamento e gerenciamento de ocorrências no ambiente acadêmico, garantindo organização, rastreabilidade e eficiência na resolução de problemas.  

---

## Levantamento de Requisitos  

Os requisitos foram levantados com base nos artefatos produzidos anteriormente (casos de uso, modelo de domínio e protótipos), além de uma coleta colaborativa entre os membros do grupo.  

**Principais requisitos identificados:**  

- Registro centralizado de ocorrências.  
- Acompanhamento do status.  
- Organização por categorias.  
- Direcionamento para equipe responsável.  
- Registro de soluções aplicadas.  
- Consulta ao histórico.  
- Facilidade de uso.  

---

## Funcional  

O aluno ou funcionário acessa o sistema e realiza o registro de uma ocorrência informando categoria, local e descrição, e o sistema valida os dados, registra a ocorrência e gera um número de protocolo.  

O usuário consulta o status de suas ocorrências, e o sistema apresenta as informações atualizadas.  

O usuário pode anexar evidências à ocorrência, e o sistema armazena os arquivos associados.  

A equipe responsável visualiza as ocorrências atribuídas, e o sistema apresenta a lista organizada.  

A equipe responsável atualiza o status da ocorrência, e o sistema registra a alteração no histórico.  

A equipe responsável registra a solução aplicada, e o sistema armazena essa informação para consulta futura.  

---

## Segurança  

- Toda utilização do sistema requer autenticação do usuário por meio do Portal Acadêmico.  
- O acesso ao sistema deve ser controlado por perfis (aluno, funcionário e equipe responsável).  
- Apenas a equipe responsável pode atualizar o status das ocorrências e registrar soluções.  
- O sistema deve garantir proteção contra acesso não autorizado aos dados.  

---

## Usabilidade  

### Fatores Humanos  

- O sistema deve apresentar interface simples e intuitiva, facilitando o uso por usuários com diferentes níveis de conhecimento tecnológico.  
- O texto deve ser claro e legível em telas de dispositivos comuns (computadores e celulares).  
- As ações principais, como registrar ocorrência e consultar status, devem estar facilmente acessíveis.  
- O sistema deve permitir que o usuário realize operações de forma rápida e com baixo risco de erro.  
- O sistema deve fornecer feedback visual ao usuário (mensagens de confirmação, erro e sucesso).  
- A navegação entre telas deve ser clara e objetiva.  

---

## Confiabilidade  

### Facilidade de recuperação  

- Em caso de falha durante o registro de uma ocorrência, o sistema deve preservar os dados informados sempre que possível.  
- O sistema deve garantir que nenhuma ocorrência registrada seja perdida.  
- O histórico de alterações das ocorrências deve ser mantido para consulta futura.  

---

## Desempenho  

- O sistema deve registrar uma ocorrência em até 3 segundos em 90% das vezes.  
- A consulta de ocorrências deve ser realizada em até 2 segundos em 90% das vezes.  
- O sistema deve suportar múltiplos usuários simultâneos sem degradação significativa de desempenho.  

---

## Regras de Negócio  

- Toda ocorrência deve possuir um número de protocolo único.  
- Toda ocorrência deve iniciar com status **“Aberta”**.  
- Apenas a equipe responsável pode alterar o status da ocorrência.  
- Uma ocorrência deve pertencer a uma única categoria.  
- Uma ocorrência pode possuir múltiplos anexos.  
- O histórico de alterações deve ser mantido.  
- O usuário só pode visualizar ocorrências que ele registrou, exceto a equipe responsável.  

---