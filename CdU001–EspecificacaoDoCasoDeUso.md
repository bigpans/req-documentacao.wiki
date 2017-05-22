# CdU001 - Pesquisar locais de coleta

**Resumo**: pesquisar locais que fazem a coleta do lixo eletrônico escolhido.  
**Tipo**: Concreto     
**Atores**:  
 - *Primário*: Usuário/cliente do sistema  
 - *Secundário*: Definir o(s) ator(es) secundário(s), se houver  

## Fluxo Principal de Eventos:
P1. O ator solicita pesquisar pontos de coleta de lixo eletrônico .  
P2. O sistema apresenta a lista de equipamentos. ([IV001](./prototipos#iv001), [RNG001](./regras_mensagens#rng001), [MSG001](./regras_mensagens#msg001) )   
P3. O ator escolhe o equipamento. ([A1](#a1))      
P4. O sistema apresenta o campo de cep.     
P5. O ator preenche o campo de cep.    
P6. O sistema mostra o mapa com os pontos encontrados.     
P7. O usuário escolhe um ponto.    
P8. O sistema mostra as informações da empresa localizada naquele ponto. ()

## Fluxos Alternativos:  

<a name="a1"/>    

### A1 Encerrar busca.  
A1.1. Entre P1 e P6, a qualquer momento, o ator solicita encerrar busca.  
A1.2. O sistema solicita confirmação de cancelamento.  
A1.3. O usuário confirma.    
A1.4. O caso de uso encerra.   

<a name="a2"/>

### A2. Calcular a rota até o destino (ponto de coleta escolhido).   
A2.1. Em P8, o ator solicita traçar uma rota até o ponto de coleta.     
A2.2. O sistema apresenta as alternativas de locomoção.     
A2.3. O ator escolhe a opção desejada.     
A2.4. O sistema exibe no mapa a rota.   
A2.5. O caso de uso encerra.

<a name="a3"/>

### A3. Solicitar coleta à domicílio.   
A3.1. Em P8, o ator solicita coleta à domicílio.   
A3.2. O sistema exibe o formulário de solicitação de coleta à domicílio.    
A3.3. O ator preenche o formulário.    
A3.4. O sistema exibe uma mensagem.    
A3.5. O caso de uso encerra.

## Fluxos de Exceção:  

<a name="e1"/>

### E1. O sistema não encontra pontos de coleta próximos.     
E1.1. Em P6, o sistema exibe mensagem.      
E1.2. O ator solicita aumentar o raio de busca.      
E1.3. O sistema mostra as alternativas.    
E1.4. O ator escolhe a alternativa.    
E1.5. O ator solicita nova busca.    
E1.6. O sistema exibe o novo resultado.    
E1.7. Retorna para P7.  

### E2. Cep inválido.   
E2.1. Em P5, o sistema apresenta uma mensagem de erro.    
E2.2. O ator solicita nova tentativa.    
E2.3. O sistema retorna à página de preenchimento de cep.    
E2.4. O ator preenche o cep novamente.    
E2.5. Retorna para P6.