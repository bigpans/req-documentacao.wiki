# Requisitos Não Funcionais

## Usabilidade  
* Um novo usuário deverá conseguir utilizar o sistema sozinho após no máximo uma hora de instrução. 
* O sistema será web e seu design deverá ser responsivo, podendo ser acessado por computadores, _smartphones_ ou _tablets_.
* O padrão visual do sistema deverá corresponder ao template disponível em "https://blackrockdigital.github.io/startbootstrap-sb-admin-2/", os menus de navegação do sistema deverão ficar localizados na lateral esquerda da tela.
* O sistema deverá mostrar mensagens de erro, de alerta ou de sucesso para o usuário sempre que o mesmo executar alguma operação no sistema.

## Confiabilidade
* O sistema deverá estar disponível 24 horas por dia e 7 dias por semana, salvo durante a janela de atualização e manutenção do sistema que será às quartas-feiras às 09 horas da manhã, este processo não poderá  ultrapassar duas horas.
* Deverá ser realizado através de alguma ferramenta ou algum script próprio cópias de segurança do banco de dados da aplicação (dump), as cópias deverão ser realizadas diariamente à meia-noite.
* Em caso de falha no banco de dados, o mesmo deverá ser restaurado em no máximo 60 horas.
* Após detecção de falhas ou erros na aplicação, os mesmos deverão ser corrigidos em no máximo 24 horas. 
* Não mais do que 1 cadastro em cada 100 podem ser perdidos devido a falhas de software.

## Performance  
* O sistema deverá trazer o resultado de pesquisas solicitadas em no máximo 10 segundos com 200 usuários simultâneos conectados.
* O sistema deverá suportar no mínimo 800 transações por segundo.

## Suportabilidade
* O sistema deverá ter uma cobertura de no mínimo 98% da regra de negócio em testes unitários.
* Os testes unitários deverão ser implementados utilizando o framework JUnit (http://junit.org/junit4/).
* Após a construção (build) do sistema um arquivo “.jar” deverá ser gerado. O arquivo “.jar” gerado deverá ser instalado em um container “Docker” (https://www.docker.com/) que deverá estar instalado em um servidor Linux.
* O sistema deverá funcionar no navegador Google Chrome na versão 58.0.3029.96 e no navegador Mozilla Firefox na versão 53.0.2.

## Interfaces com Usuário
* A interface do usuário deve estar completamente de acordo com o protótipo aprovado pelo dono do produto, para qualquer alteração nos padrões da interface os protótipos deverão ser previamente atualizados e uma nova aprovação será necessária.  
* As cores de fundo padrões dos menus de navegação e do cabeçalho do sistema deverão seguir os padrões de cores da empresa responsável pelo mesmo.
* Para os formulários e tabelas contidos no sistema a cor de fundo deverá ser  #e7e3e3 (Whisper).
* O sistema não deverá utilizar tamanhos de letras muito pequenas, todas as fontes deverão ter um tamanho mínimo 12 pixels.
* O sistema não deverá possuir letras em cores com baixo contraste.

## Padrão de Navegação e Leiaute
* No cabeçalho do sistema haverá menus relacionados a sessão do usuário e as configurações do mesmo.
* Todas as demais telas e funcionalidades deverão ser acessadas através de um menu lateral a esquerda.
* Cada página do sistema deverá ser acessada através do clique do mouse sobre o menu correspondente a ela.
* Todas as tabelas deverão exibir um painel para filtrar os registros que estão sendo exibidos nela, neste painel  deverá haver um campo para selecionar quantos registros por vez deverão ser exibidos, cada linha da tabela corresponderá a um registro. 
* Caso um usuário possua permissão de edição de registros na tabela que está sendo exibida, a primeira coluna deverá conter um botão de edição. Ao clicar neste botão os dados da linha da tabela deverão ser carregados em uma nova página em um formulário.
* Todos os formulários de cadastro e/ou edição de registros deverão possuir um botão para submeter os dados inseridos e/ou modificados e um botão para voltar para a tabela correspondente ao formulário.

## Consistência das Interfaces com Usuário
* O controle de navegação entre as páginas do sistema deverá ocorrer através dos menus na lateral esquerda e dos links de configurações e notificações no canto direito do cabeçalho do sistema.
* Quando o sistema for exibido em uma janela com menos de 770 pixels de largura, os menus da lateral esquerda deverão sair da lateral e deverão ser exibidos abaixo do cabeçalho ocupando toda a largura disponível.
* Será permitido também redirecionar o usuário entre as páginas através de links ou botões dentro do contexto da página atual, por exemplo através dos botões de editar dentro de tabelas, que deverão redirecionar o usuário para uma página de edição de registro com um formulário. 
* A resolução mínima do sistema deverá ter 350 pixels de largura(width) e o conteúdo das páginas deverão se redimensionar automaticamente em resoluções superiores.
* Todo o campo de entrada de dados, deverá possuir uma limitação máxima de caracteres que poderão ser digitados.
* O sistema deverá eliminar a necessidade de digitação de pontos, barras e traços em campos de CEP, CPF, CNPJ, data e valores monetários. Todos estes campos deverão possuir uma máscara que irão inserir estes caracteres especiais automaticamente.

## Interfaces com Sistemas Externos
* O sistema utilizará a api do Google Maps (https://developers.google.com/maps/documentation/javascript/adding-a-google-map) para exibir os locais de descarte de lixos eletrônicos em um mapa para os usuários, os dados dos locais serão enviados para a API do  Google Maps no formato de objetos Javascript. Esta API possui limite máximo de quotas de consultas por período de tempo, conforme a utilização do sistema for crescendo será necessário atualizar o contrato de utilização da API.

## Interfaces de Hardware
*  O hardware será composto por um servidor e diversos dispositivos clientes. Qualquer equipamento que possua um dos browsers suportados pela aplicação instalados e com acesso à internet poderá ser um cliente.
* O servidor onde será instalado o sistema deverá ter no mínimo 8 GB de memória RAM e 500 GB de espaço em disco.
* O processador do servidor deverá ter uma configuração mínima de 4 núcleos com 2.20 GHz de clock por núcleo.

## Interfaces de Comunicação
* O servidor estará ligado a uma rede local TCP/IP com um IP fixo e deverá haver um endereço IP fixo externo válido que esteja apontando para o IP fixo local do servidor. 
* Os clientes acessarão o sistema através do protocolo HTTP na porta 80 por qualquer cliente conectado na rede local do servidor ou na internet simplesmente digitando o endereço de IP externo do servidor na barra de endereços em um dos browsers compatíveis.

## Licenciamento
* O sistema será de código fechado, sendo vedada a sua distribuição, somente o time de desenvolvimento deverá ter acesso ao código fonte do sistema mediante prévio acordo de confidencialidade. 
* Apesar de possuir código fechado, o sistema ficará disponível na web e será de livre utilização.

## Legal
<sub> _Defina aqui todas as restrições legais, garantias, declarações de propriedades e patentes, marcas registradas, logos ou questões de adequações que o software deve possuir._ </sub>  

* O sistema será de propriedade do IFRS - Campus Canoas.
* O software ficará disponível para uso externo ao IFRS, onde será implementado, através da internet.


## Padrões
<sub> _Defina aqui os padrões e referências  aplicáveis ao sistema em desenvolvimento. Por exemplo, defina aqui as restrições legais (legislação trabalhista, por exemplo), regulatórias, padrões da indústria para usabilidade, interoperabilidade, internacionalização, operacionalização, instruções normativas, etc._ </sub>  
* A metodologia de desenvolvimento será o _Scrum_. 
* A linguagem de programação do back-end da aplicação será o Java 8, utilizando o framework _Spring Boot_ versão 1.5.3 (https://projects.spring.io/spring-boot/).
* Para o controle de acesso de usuários e o gerenciamento da segurança de páginas e funcionalidades restritas será utilizado o framework _Spring Security_ versão 5.0.0.
* O banco de dados utilizado deverá ser o PostgreSQL versão 9.6.2.

## Documentação do sistema
* A documentação deverá estar disponível dentro do próprio sistema em um menu de ajuda.
* A documentação deverá explicar como executar passo a passo cada uma das funcionalidades do sistema.
* Todo o time de desenvolvimento deverá ser responsável por manter a documentação atualizada sempre que uma funcionalidade for implementada, modificada ou atualizada.

