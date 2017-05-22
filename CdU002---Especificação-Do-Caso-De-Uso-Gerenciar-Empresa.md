# CdU002 - Gerenciar Empresa

**Resumo**: resumo do caso de uso.  
**Tipo**: Concreto / Abstrato  
**Atores**:  
 - *Primário*: Gerente 
 - *Secundário*: Funcionário 

## Fluxo Principal de Eventos:
P1.O ator acessa a área da empresa.  
P2. O ator solicita cadastrar uma nova empresa.  
P3. O sistema apresenta um formulário para cadastro dos dados da empresa.  
P4. O ator preenche os dados da empresa no formulário.  
P5. O ator solicita salvar os dados inseridos no formulário.  
P6. O sistema apresenta uma mensagem solicitando confirmação do cadastro.  
P7. O ator confirma o cadastro dos dados.  
P8. O sistema exibe uma mensagem de cadastro efetuado com sucesso.  
P8. O sistema exibe um botão para o ator se autenticar no sistema.  
P9. O caso de uso se encerra.  


## Fluxos Alternativos:  

<a name="a1"/>    

### A1 Alterar dados do cadastro da empresa  
A1.1. Em P2, caso a empresa já esteja cadastrada no sistema, o ator deverá se autenticar no sistema.  
A1.2. O sistema retornará um painel para gerenciamento da empresa.  
A1.3. O ator solicita editar dados da empresa.  
A1.4. O sistema apresenta um formulário para edição dos dados da empresa, similar ao formulário de cadastro de empresa. 
 
A1.5. O ator altera os dados da empresa no formulário e salva.  
A1.6. O ator confirma a edição dos dados.  
A1.7. O sistema exibe uma mensagem de edição efetuada com sucesso.  
A1.8. O caso de uso se encerra.


<a name="a2"/>

### A2. Gerenciar produtos   
A2.1. Em A1.2 o ator seleciona à opção gerenciar produtos.  
A2.2. O sistema exibe uma lista com os locais de coleta cadastrados para a empresa.  
A2.3. O ator seleciona um do locais de coleta cadastrados.  
A2.4. O sistema exibe uma lista com todos os produtos permitidos.  
A2.5. O ator seleciona com quais produtos o local de coleta selecionado irá trabalhar.  
A2.6. O ator salva as modificações efetuadas para cada local de coleta.  
A2.7. O sistema exibe uma mensagem de local de coleta atualizado com sucesso.  
A2.8. O caso de uso se encerra.  

<a name="a3"/>

### A3. A1 Encerrar Gerenciamento da Empresa.  
A1.1. Entre P1 e P6, a qualquer momento, o ator solicita encerrar busca.  
A1.2. O sistema solicita confirmação de cancelamento.  
A1.3. O usuário confirma.  
A1.4. O caso de uso encerra.  

## Fluxos de Exceção:  

<a name="e1"/>

### E1. CNPJ inválido  
E1.1. Em P7, o sistema detecta que o CNPJ está invalido.  
E1.2. O sistema exibe uma mensagem. MSG: “CNPJ inválido”.  
E1.3. O ator cadastra o CNPJ novamente.  
E1.4. O sistema retorna para P5.