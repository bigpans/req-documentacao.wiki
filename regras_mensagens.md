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
Mensagem a ser apresentada ao usuário (**Sem conexão com o servidor**]  
### MSG002:  
Mensagem a ser apresentada ao usuário (**Atualize sua aplicação**]
### MSG003:  
Mensagem a ser apresentada ao usuário (**Endereço não localizado**]
### MSG004:  
Mensagem a ser apresentada ao usuário (**Ative sua localização**]      
