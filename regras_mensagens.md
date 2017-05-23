# Especificações de Regras de Negócio e Mensagens do Sistema 

## 1. Regras de Negócio
<sub>_Regras de negócio são declarações que definem ou restringem algum aspecto do negócio e que podem ser implementadas por um sistema computacional. Elas são definidas através de uma declaração independente que especifica a execução de uma ou mais ações quando determinada condição é satisfeita. Regras de negócio restringem o comportamento do sistema e fazem parte de um ou mais casos de uso._</sub>  

## 1.1 Regras do [CdUSO01 - Pesquisar locais de coleta](https://github.com/bigpans/req-documentacao/wiki/CdU001%E2%80%93EspecificacaoDoCasoDeUso#cdu001---pesquisar-locais-de-coleta)

### RNG001  
Todos os campos do formulário de solicitação de coleta a domicílio deverão ser preenchidos. 
### RNG002  
O campo de cep deverá ter espaço para cinco números antes do traço e, após o traço, espaço para mais três números.  
### RNG003  
 Não serão aceitos letras ou símbolos no campo de CEP.  
### RNG004
Para efetuar a busca, deverá ser informado um equipamento e um cep válido.  
### RNG005
Para traçar uma rota,o usuário deverá habilitar sua localização e selecionar um ponto de coleta.  
### RNG006
Para concluir uma solicitação de coleta,o usuário deverá confirmar o cadastro através do link que receberá via e-mail.  
### RNG007
Caso o usuario nao possa localizar um ponto de coleta, sugerir ao mesmo que aumente o raio de busca.   
### RNG008
Durante a pesquisa de locais de coleta, caso o usuário se desconecte da internet, deverá aparecer uma mensagem de que é necessário estar conectado para concluir a pesquisa.
### RNG009  
Caso o usuário esteja com o javascript do navegador desabilitado, deverá aparecer uma mensagem de que é necessário habilitar o javascript para rodar o sistema.

## 1.2 Regras do [CdUSO02 - Gerenciar Empresa](https://github.com/bigpans/req-documentacao/wiki/CdU002---Especifica%C3%A7%C3%A3o-Do-Caso-De-Uso-Gerenciar-Empresa#cdu002---gerenciar-empresa)
 
### RNG001
Todos os campos do cadastro de empresa deverão ser preenchidos.    
### RNG002
Para gerenciar os dados do cadastro da empresa, o gerente deverá efetuar o login, informando seu e-mail e senha cadastrados.    
### RNG003
Os relatórios serão disponibilizados em formato pdf.  
### RNG004  
Os relatórios poderão ter, no máximo, 10 MB.  
### RNG005
Apenas o gerente poderá editar os dados da empresa.  
### RNG006
Apenas o gerente pode gerenciar os funcionários da empresa.    
### RNG007
A empresa deverá aceitar os termos e condições propostos para concluir seu cadastramento.  
### RNG008
A empresa deverá cadastrar, no mínimo, um tipo de lixo eletrônico presente em uma lista predefinida.   
### RNG009  
A empresa deverá aguardar um dia útil para que seus dados sejam conferidos e ela possa prosseguir cadastrando pontos de coleta e materais que ira coletar.
### RNG009  
Ao cadastrar um ponto de coleta, a empresa deve obrigatóriamente atribuir no mínimo um tipo de material a ser coletado neste local.  
### RNG010  
Apenas o gerente pode gerenciar os beneficios que uma empresa pode garantir aos clientes.  
### RNG011  
Apenas o gerente pode gerenciar os pontos de coleta de uma empresa.  
### RNG012  
Apenas o gerente pode gerenciar descontos garantidos por uma empresa.  
  
***

## 2. Mensagens do Sistema  
<sub>_Mensagens do sistema definem todos os diálogos apresentados na interface com o usuário e podem estar associados a uma ou mais regras de negócio ou casos de uso._</sub>  

### MSG001:  
PONTO DE COLETA ENCONTRADO! Clique no Pin para ver mais informações sobre a empresa   
### MSG002:  
OBRIGADO PELA SUA SOLICITAÇÃO! Foi enviado um e-mail para confirmar o seu cadastro e a sua solicitação. Lembre-se de verificar no spam caso o e-mail não esteja na caixa de entrada. 
### MSG003:  
SOLICITAÇÃO CONFIRMADA! Seu cadastro foi confirmado e a sua solicitação de coleta também, agora basta aguardar no horário marcado! Abaixo estão os dados da sua solicitação, que também foram enviados para o seu e-mail: “Dados da solicitação” 
### MSG004:  
COLETA CANCELADA! Seu pedido de coleta foi cancelado com sucesso, abaixo os dados: “Dados da solicitação” 
### MSG005:  
CEP INVÁLIDO
### MSG006:  
NÃO FORAM ENCONTRADOS PONTOS DE COLETA! Tente aumentar o raio de busca! 
### MSG007:  
Deseja cancelar a busca? 
### MSG008:  
Estamos muito contentes em saber que você está interessado a tornar o planeta mais limpo! Enviamos um email de confirmação para você para validar o seu cadastro. Lembre-se de verificar se o email não caiu na caixa de spam. Após a validação deste cadastro iremos efetuar uma verificação de dados de sua empresa, este processo deve demorar no máximo 1 dia útil. Após esta verificação você já poderá começar a usufruir de nosso sistema. 
### MSG009:  
VALIDAÇÃO CONCLUÍDA! Parabéns! Você já pode começar a usar o nosso sistema, basta entrar com os dados preenchidos no cadastro. Uma cópia destes dados foi enviada para o seu e-mail. 
### MSG0010:  
Alteração realizada com sucesso! 
### MSG0011:  
Deseja encerrar a operação?
### MSG0012:    
CNPJ INVÁLIDO 
### MSG0013:    
Senha e confirmação de senha não conferem.
### MSG0014:    
Funcionário cadastrado com sucesso.  
### MSG0015:    
Confirmar cadastro da empresa?  
### MSG0016:    
Cadastro da empresa realizado com sucesso.  
### MSG0017:    
Local de coleta atualizado com sucesso.  
### MSG0018:    
É necessário estar conectado na internet para realizar a pesquisa.   
### MSG0019:    
O navegador deve estar com o javascript habilitado para utilização do sistema.  
### MSG0020:    
Há um campo vazio no formulário.  
          
