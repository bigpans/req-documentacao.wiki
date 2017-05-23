# Especificações de Regras de Negócio e Mensagens do Sistema 

## 1. Regras de Negócio
<sub>_Regras de negócio são declarações que definem ou restringem algum aspecto do negócio e que podem ser implementadas por um sistema computacional. Elas são definidas através de uma declaração independente que especifica a execução de uma ou mais ações quando determinada condição é satisfeita. Regras de negócio restringem o comportamento do sistema e fazem parte de um ou mais casos de uso._</sub>  

## 1.1 Regras do [CdUSO01 - Pesquisar locais de coleta](https://github.com/bigpans/req-documentacao/wiki/CdU001%E2%80%93EspecificacaoDoCasoDeUso#cdu001---pesquisar-locais-de-coleta)

### RNG001  
Todos os campos do formulário de solicitação de coleta a domicílio deverão ser preenchidos. 
### RNG002  
O campo de cep deverá ter espaço para cinco números antes do traço e, após o traço, espaço para mais três números. Não serão aceitos letras ou símbolos.   
### RNG003
Para efetuar a busca, deverá ser informado um equipamento e um cep válido.  
### RNG004
Para traçar uma rota,o usuário deverá habilitar sua localização e selecionar um ponto de coleta.  
### RNG005
Para concluir uma solicitação de coleta,o usuário deverá confirmar o cadastro através do link que receberá via e-mail.  

## 1.2 Regras do [CdUSO02 - Gerenciar Empresa](https://github.com/bigpans/req-documentacao/wiki/CdU002---Especifica%C3%A7%C3%A3o-Do-Caso-De-Uso-Gerenciar-Empresa#cdu002---gerenciar-empresa)
 
### RNG004
Todos os campos do cadastro de empresa deverão ser preenchidos.    
### RNG005
Para gerenciar os dados do cadastro da empresa, o gerente deverá efetuar o login, informando seu e-mail e senha cadastrados.    
### RNG006
Os relatórios serão disponibilizados em formato pdf.  
### RNG007  
Os relatórios poderão ter, no máximo, 10 MB.  
### RNG008
O cadastro poderá ser atualizado quando houver alguma modificação nos dados da empresa.  
### RNG009
Apenas o gerente pode gerenciar os dados da empresa.  
### RNG010
A empresa deverá aceitar os termos e condições propostos para concluir seu cadastramento.  
### RNG010
A empresa deverá cadastrar, no mínimo, um tipo de lixo eletrônico presente em uma lista predefinida.   
### RNG011

***

## 2. Mensagens do Sistema  
<sub>_Mensagens do sistema definem todos os diálogos apresentados na interface com o usuário e podem estar associados a uma ou mais regras de negócio ou casos de uso._</sub>  

### MSG001:  
PONTO DE COLETA ENCONTRADO! Clique no Pin para ver mais informações sobre a empresa (**Sem conexão com o servidor**]  
### MSG002:  
OBRIGADO PELA SUA SOLICITAÇÃO! Foi enviado um e-mail para confirmar o seu cadastro e a sua solicitação. Lembre-se de verificar no spam caso o e-mail não esteja na caixa de entrada. (**Atualize sua aplicação**]
### MSG003:  
SOLICITAÇÃO CONFIRMADA! Seu cadastro foi confirmado e a sua solicitação de coleta também, agora basta aguardar no horário marcado! Abaixo estão os dados da sua solicitação, que também foram enviados para o seu e-mail: “Dados da solicitação” (**Endereço não localizado**]
### MSG004:  
COLETA CANCELADA! Seu pedido de coleta foi cancelado com sucesso, abaixo os dados: “Dados da solicitação” (**Ative sua localização**]   
### MSG005:  
CEP INVÁLIDO
### MSG006:  
NÃO FORAM ENCONTRADOS PONTOS DE COLETA! Tente aumentar o raio de busca! (**Atualize sua aplicação**]
### MSG007:  
Deseja cancelar a busca? (**Atualize sua aplicação**]
### MSG008:  
Estamos muito contentes em saber que você está interessado a tornar o planeta mais limpo! Enviamos um email de confirmação para você para validar o seu cadastro. Lembre-se de verificar se o email não caiu na caixa de spam. Após a validação deste cadastro iremos efetuar uma verificação de dados de sua empresa, este processo deve demorar no máximo 1 dia útil. Após esta verificação você já poderá começar a usufruir de nosso sistema. (**Atualize sua aplicação**]
### MSG009:  
VALIDAÇÃO CONCLUÍDA! Parabéns! Você já pode começar a usar o nosso sistema, basta entrar com os dados preenchidos no cadastro. Uma cópia destes dados foi enviada para o seu e-mail. (**Atualize sua aplicação**]
### MSG0010:  
Alteração realizada com sucesso! (**Atualize sua aplicação**]
### MSG0011:  
Deseja encerrar a operação? (**Atualize sua aplicação**]
### MSG0012:    
CNPJ INVÁLIDO (**Atualize sua aplicação**]
### MSG0013:    
Senha e confirmação de senha não conferem.
### MSG0014:    
Funcionário cadastrado com sucesso.
          
