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
<sub> _Defina aqui como o produto ou sistema se comportará em situações de estresse ou adversas. Defina os níveis de aceitação e como eles serão medidos e avaliados. Tópicos sugeridos são disponibilidade,  frequência de falhas e recuperação._ </sub>  

## Suportabilidade
* O sistema deverá ter uma cobertura de 98% da regra de negócio em testes unitários.
* Os testes unitários deverão ser implementados utilizando o framework JUnit (http://junit.org/junit4/).
* Após a construção (build) do sistema um arquivo “.jar” deverá ser gerado. O arquivo “.jar” gerado deverá ser instalado em um container “Docker” (https://www.docker.com/) que deverá estar instalado em um servidor Linux.
* O sistema deverá ser testado no navegador Google Chrome na versão 58.0.3029.96 e no navegador Mozilla Firefox na versão 53.0.2.


## Interfaces com Usuário
<sub> _Defina aqui os requisitos referentes a interface com o usuário. Considere as demandas do cliente quanto ao padrão visual a ser adotado através da definição de estilo, cores, grau de interação, etc._ </sub>  

## Padrão de Navegação e Leiaute
<sub> _Defina aqui como as grandes áreas do sistema devem se relacionar e se agrupar._ </sub>  

## Consistência das Interfaces com Usuário
<sub> _Defina aqui como habilitar os usuários a predizer o que irá acontecer através da definição de controle de navegação, tamanhos e formatos das telas, locais para entrada e apresentação de dados, etc._ </sub>  

## Interfaces com Sistemas Externos
<sub> _Defina aqui se existem sistemas externos no qual o sistema em desenvolvimento deve se comunicar. Inclua as restrições entre estes sistemas como o formato em que os dados serão transportados de um para outro, a definição do protocolo de comunicação, etc. Defina aqui a interface que cada sistema irá fornecer (formato de dados)._ </sub>  

## Interfaces de Hardware
<sub> _Defina aqui se existe alguma interface de hardware necessária para o sistema, incluindo a estrutura lógica local, endereços físicos, comportamento esperado, etc._ </sub>  

## Interfaces de Comunicação
<sub> _Descreva aqui qualquer interface de comunicação com outros sistemas como LAN (Local Area Network), dispositivos de serviços remotos, etc._ </sub>  

## Licenciamento
<sub> _Defina aqui as condições de licenciamento e distribuição do sistema ou outras restrições que o software deva exibir._ </sub>  

## Legal
<sub> _Defina aqui todas as restrições legais, garantias, declarações de propriedades e patentes, marcas registradas, logos ou questões de adequações que o software deve possuir._ </sub>  

## Padrões
<sub> _Defina aqui os padrões e referências  aplicáveis ao sistema em desenvolvimento. Por exemplo, defina aqui as restrições legais (legislação trabalhista, por exemplo), regulatórias, padrões da indústria para usabilidade, interoperabilidade, internacionalização, operacionalização, instruções normativas, etc._ </sub>  

## Documentação do sistema
<sub> _Defina aqui os requisitos para a documentação online do sistema, sistemas de ajuda e sobre o sistema, novidades, etc. Defina o que é esperado de documentação e quem será responsável por cria-la._ </sub>  

