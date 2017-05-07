# Documento de Visão  
  
## 1. Objetivo  
 O sistema será focado no auxilio, orientação e conscientização do usuário quanto aos problemas que podem ser ocasionados pelo descarte impróprio de materias eletrônicos. focando nas potencialidades requeridas pelos afetados e usuários-alvo, e como estes requisitos foram abordados no sistema.
 O objetivo da aplicação é fazer com que as pessoas descartem os lixos eletrônicos que possuem em suas casas da melhor forma possível visando o seu proprio bem e o bem comum.

## 2. Descrição do Problema
<sub>_As preocupações com sutentabilidade e descarte adequeado de materiais contaminantes motivam as pessoas a buscarem informações sobre o descarte de lixo eletrônico._</sub> 

 A falta de informação e orientação sobre a maneira de descarte correta de material eletrônico afeta à todas as pessoas, já que o descarte incorreto do resíduo eletrônico pode causar danos ao meio ambiente . O acúmulo de lixo eletrônico em lugar indevido pode contaminar o meio ambiente (solo e água) e prejudicar o ecossistema ao seu redor direta ou indiretamente.
 O aplicativo informará locais corretos para o descarte do lixo eletrônico, evitando que os materiais se acumulem em locais impróprios ou inseguros para a saúde comum. 


## 3. Definição das Partes Interessadas  

### Cliente  

 1. **Nome**: Roberto Manganês 

   - **Descrição**: Senhor de meia idade, casado que é incentivado pela sua esposa a adotar mais praticas sustentáveis.

   - **Responsabilidades**: As responsabilidades de Roberto se definem por adotar o costume de descartar o material de acordo com os padrões cadastrados na aplicação e nos locais orientados pelo mesmo. 

 2. **Nome**: Débora Senagnam
   - **Descrição**: Fotógrafa profissional, interessada em sustentabilidade devido ao seu gosto por sites de notícias.
   - **Responsabilidades**: Débora sabe que é necessário descartar o lixo eletrônico de forma adequada, e quer realizar isso da melhor maneira possível.

 3. **Nome**: RS Recicla
  - **Descrição**: Empresa, cujo objetivo, é recolher e reciclar materiais eletrônicos descartados.
  - **Responsabilidades**: Recolher e reciclar o lixo eletrônico, de acordo com as leis que regulamentam esta atividade no Brasil.

### Time de Desenvolvimento

 1. **Nome**: _Newton Torres Winter_  
   - **Descrição**: _Aluno participante da criação e desenvolvimento do projeto_  
   - **Responsabilidades**: _Responsável pelo gerenciamento, análise e desenvolvimento do projeto_   

 2. **Nome**: _Nícolas de Souza Wojcichoski_  
   - **Descrição**: _Especificação de requisitos e desenvolvimento do projeto._  
   - **Responsabilidades**: _Apresenta propostas de soluções técnicas para resolução do problema e fabrica o documento de requisitos não funcionais do projeto._   


 3. **Nome**: _Matheus da Costa Rodrigues_  
   - **Descrição**: _Responsável pela documentação e desenvolvimento do projeto._  
   - **Responsabilidades**: _Documentar o desenvolvimento e planejamento do projeto à fim de que seja o mais descritivo e breve possível._

 4. **Nome**: _Maurício da Cunha Blum_  
   - **Descrição**: _Responsável pelos mapas de empatia e administração do repositório._  
   - **Responsabilidades**: _Administrar o repositório e desenvolvimento e commits dos mapa de empatia._

##  Descrição do Produto  

Para pessoas interessadas em descartar produtos eletrônicos, mas sem conhecimento sobre os locais apropriados para isso.  
**Necessidade**: descartar lixo eletrônico.
**Oportunidade**: Conhecer os locais apropriados para isso.
  O **https://reciclagemdomanganes.com** É um **App** que **se diferencia dos demais porque informa à pessoa da localização dos pontos, sem pressioná-la, deixando à sua vontade, quando e onde fazer o descarte.**  
Os concorrentes são sites que oferecem serviços de localização de pontos de coleta de resíduo eletrônico, como o http://www.ecycle.com.br .
**Nosso produto se diferencia dos demais porque não apresenta propagandas na página, nem oferece serviço para mandar e-mails com avisos sobre produtos para vender.**  

## 5. Necessidades e Funcionalidades do Produto  

### 1. Cadastrar empresa  
 - **Benefício**: Critico 
 - **Funcionalidades**:  
    1. Descrição/Nome da Funcionalidade do sistema 1.1
     Descrição: cadastrar uma empresa de recolhimento de lixo eletrônico, informando seu nome, CNPJ, endereço, bairro, cidade, cep, e-mail, telefones e equipamentos aceitos para reciclagem./ Nome da funcionalidade: cadastrar empresa
       - Atores Envolvidos: empresas 
    2. Descrição/Nome da Funcionalidade do sistema 1.2  
       - Atores Envolvidos:  

### 2. Pesquisa de locais/pontos de recolhimento do lixo eletrônico   
 - **Benefício**: Critico  
 - **Funcionalidades**:  
    1. Descrição/Nome da Funcionalidade do sistema 2.1
     Descrição: escolher, na lista pré-definida de nomes de equipamentos, o produto a ser descartado, e o cep do local tomado como referência para busca. /Nome da funcionalidade: inserir informações para busca  
       - Atores Envolvidos: clientes/usuários do software
    2. Descrição/Nome da Funcionalidade do sistema 2.2  
       - Atores Envolvidos:  

### 3. Excluir empresas
 - **Benefício**: Importante
 - **Funcionalidades**:
    1. Descrição/Nome da Funcionalidade do sistema 3.1
      Descrição: solicitar exclusão da empresa. /Nome da funcionalidade: excluir empresa
       - Atores Envolvidos: empresas 


## 6. Proposta de Solução Tecnológica Escolhida  
  O sistema será desenvolvido para ser acessado através de um navegador web, qualquer dispositivo com acesso a internet e que rode um dos navegadores suportados pelo sistema deverá conseguir utilizá-lo. 

 No desenvolvimento do sistema serão utilizadas tecnologias como as linguagens de programação Java e Javascript, o banco de dados PostgreSQL, os frameworks Hibernate, Spring Boot e Spring Data JPA.

  Para disponibilizar o sistema via navegador web, será utilizado um servidor rodando uma distribuição do sistema operacional Linux e o container de aplicações Docker. Para o sistema ser acessado via internet, deverá haver um endereço IP externo válido na internet que aponte para o endereço IP do servidor em sua rede local. 

## 7. Restrições  
_Relacionar os fatores que afetam a perfeita implementação das características propostas para o sistema, descrevendo premissas assumidas; restrições à modelagem, implantação e operacionalização do sistema; e dependências que estes fatores geram em relação ao desenvolvimento do aplicativo, explicitando os riscos e impactos envolvidos.   
Exemplos de Restrições:  
**Funcionais/Negócio** - Relacionar as restrições funcionais do sistema. (Ex.: “O sistema não deve permitir a visualização dos dados cadastrais do cliente, caso a declaração esteja cancelada, ou o usuário não pertença à unidade de arquivamento dos fornecedores.”)  
**Tecnológicas** - O aplicativo poderá ser executado nos navegadores Internet Explorer versão 4.0 e Mozilla Firefox;  
**Operacionais** - Relacionar as restrições operacionais do sistema; mapeamento de Perfil por Funcionalidade. (Ex.: “As bases de assunto e as tabelas de domínio devem estar devidamente criadas no ambiente XPTO para permitir a correta execução do sistema; a funcionalidade XPTO02 só é permitida para o perfil X.”)_
 



