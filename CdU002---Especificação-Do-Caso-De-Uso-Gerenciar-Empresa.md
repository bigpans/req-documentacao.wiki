# CdU002 - Gerenciar Empresa

**Resumo**: caso de uso referente ao gerenciamento do cadastro de uma empresa que mantem locais de coleta de lixos eletrônicos.  
**Tipo**: Concreto  
**Atores**: - *Primário*: Gerente da empresa.

## Fluxo Principal de Eventos:
P01. O ator acessa a área da empresa.  
P02. O ator solicita cadastrar uma nova empresa.  
P03. O sistema apresenta um formulário para cadastro dos dados da empresa.  
P04. O ator preenche os dados da empresa no formulário.  
P05. O ator solicita salvar os dados inseridos no formulário.  
P06. O sistema apresenta uma mensagem solicitando confirmação do cadastro. [MSG0015](./regras_mensagens#msg0015).    
P07. O ator confirma o cadastro dos dados.  
P08. O sistema exibe uma mensagem de cadastro efetuado com sucesso. [MSG0016](./regras_mensagens#msg0016).    
P09. O sistema exibe um botão para o ator se autenticar no sistema.  
P10. O caso de uso se encerra.  


## Fluxos Alternativos:  

<a name="a1"/>    

### A1 Alterar dados do cadastro da empresa  
A1.1. Em P02, caso a empresa já esteja cadastrada no sistema, o ator deverá se autenticar no sistema.  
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
A2.7. O sistema exibe uma mensagem de local de coleta atualizado com sucesso. [MSG0017](./regras_mensagens#msg0017).    
A2.8. O caso de uso se encerra.  

<a name="a3"/>

### A3. Gerenciar funcionários da empresa
A3.1. Em A1.2 o ator seleciona à opção gerenciar funcionários da empresa.  
A3.2. O sistema exibe uma tabela com todos os funcionários cadastrados da empresa.  
A3.3. O ator solicita incluir um novo funcionário na empresa.  
A3.4. O sistema apresenta um formulário para cadastro dos dados do novo funcionário.    
A3.5. O ator preenche todos os campos do formulário.  
A3.6. O ator solicita salvar os dados inseridos.  
A3.7. O sistema exibe uma mensagem. MSG: "Funcionário cadastrado com sucesso." [MSG0014](./regras_mensagens#msg0014).   
A3.8. O caso de uso se encerra.  

## Fluxos de Exceção:  

<a name="e1"/>

### E1. CNPJ inválido  
E1.1. Em P05, o sistema detecta que o CNPJ está invalido.  
E1.2. O sistema exibe uma mensagem. MSG: “CNPJ inválido”. [MSG0012](./regras_mensagens#msg0012).   
E1.3. O ator cadastra o CNPJ novamente.  
E1.4. O sistema retorna para P05.  

### E2. Senha e confirmação de senha não conferem  
E2.1. Em P05, o sistema verifica que a senha informada não confere com a confirmação de senha.  
E2.2. O sistema exibe uma mensagem. MSG: "Senha e confirmação de senha não conferem." [MSG0013](./regras_mensagens#msg0013).   
E2.3. O ator informa a senha novamente.  
E2.4. O ator informa a confirmação de senha novamente.  
E2.5. O sistema retorna para P05. 