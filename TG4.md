## Aplicação dos Padrões GRASP

O diagrama de sequência de projeto foi elaborado a partir do caso de uso “Registrar Ocorrência”, utilizando os princípios GRASP (General Responsibility Assignment Software Patterns) para a atribuição adequada de responsabilidades aos objetos do sistema.

---

<img width="711" height="382" alt="Diagrama sem nome drawio" src="https://github.com/user-attachments/assets/da15a96f-50ff-424a-a13a-0bcde410e140" />

---

### Controlador

O padrão Controlador foi aplicado por meio da classe **OcorrenciaController**, responsável por receber as mensagens provenientes da interface, coordenar o fluxo do caso de uso e controlar também o processo de atualização das telas.

De acordo com esse padrão, um objeto controlador deve representar o sistema, um subsistema ou um caso de uso. Nesse contexto, o **OcorrenciaController** atua como controlador do caso de uso “Registrar Ocorrência”.

**Motivo da utilização:**  
Evitar que a interface assuma responsabilidades de processamento e centralizar o controle do fluxo do sistema em um único ponto.

---

### Especialista na Informação

O padrão Especialista na Informação foi aplicado à classe **Ocorrencia**, que concentra as informações necessárias para representar uma ocorrência no sistema, como descrição, categoria, status e número de protocolo.

Segundo esse padrão, a responsabilidade deve ser atribuída ao objeto que possui as informações necessárias para realizá-la.

**Motivo da utilização:**  
Atribuir comportamentos ao objeto que possui os dados necessários, promovendo alta coesão.

---

### Criador

O padrão Criador foi aplicado ao **OcorrenciaController**, responsável pela criação de instâncias da classe **Ocorrencia**.

Esse padrão sugere que a criação de um objeto deve ser atribuída a uma classe que:
- contém ou agrega o objeto a ser criado;
- utiliza o objeto;
- possui os dados necessários para sua inicialização.

No contexto do sistema, o controller recebe os dados da interface e os utiliza para instanciar a ocorrência.

**Motivo da utilização:**  
Definir um ponto claro e adequado para a criação de objetos, facilitando a manutenção e organização do sistema.

---

### Acoplamento Baixo

O princípio de baixo acoplamento foi aplicado ao manter as dependências entre os objetos no menor nível possível.

A interface (View) não interage diretamente com os objetos de domínio, utilizando o controller como intermediário.

**Motivo da utilização:**  
Reduzir o impacto de mudanças no sistema, facilitando manutenção e evolução.

---

### Coesão Alta

O princípio de alta coesão foi aplicado ao distribuir responsabilidades de forma que cada classe possua um conjunto bem definido de funções.

- A View é responsável apenas pela interação com o usuário  
- O Controller coordena o fluxo do caso de uso  
- O Model representa os dados e regras de negócio  

**Motivo da utilização:**  
Tornar o sistema mais organizado, compreensível e com maior facilidade de manutenção.

