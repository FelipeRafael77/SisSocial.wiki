# Documento de Requisitos

Esse documento irá especificar os requisitos funcionais e não-funcionais do sistema, além de descrever como ele irá se comportar.

## Requisito 1: Relatório

Ao final do mês, deverá ser gerado um relatório, no formato PDF, com todas as medidas existentes, para ter um controle de quais estão perto do fim ou se está cumprindo mais de uma instância (Pode se cumprir tanto LA quanto PSC ao mesmo tempo). Deverá conter também: 

Quantidade de adolescentes que cumprem medidas socioeducativas.
Número de medidas socioeducativas.
Quantos adolescentes estão cumprindo LA (LIBERDADE ASSISTIDA) / PSC ( PRESTAÇÃO DE SERVIÇO COMUNITÁRIO).

OBS. :  - Virou o mês encerra o relatório.                                                                                         
  -   Guardar tudo por mês.
              -   A medida pode ser alterada, medida arquivada.


## Requisito 2: Alerta automático

O sistema deverá gerar um alerta automático ( do relatório) dia 1º de cada mês, com prazo final até dia 10 de cada mês.

## Requisito 3: Histórico

O sistema deverá conter um histórico, onde estará os AUTOS (código), toda informação do processo. A cada novo ato, um novo histórico será criado.

* Filtrar por sexo e idade.
* Separar por ato ( idade de 12 a 18 anos, excepcionalmente até os 23, quando cumpre alguma medida ).
* Ordenar por arquivados, concluídos, novos.


## Requisito 4: Sistema de cadastros

CADASTRO DO INFRATOR

Deve conter os seguintes tópicos:

* Nome
* Idade 
* CPF 
* Telefone
* Endereço 
* Comentário sobre o infrator ( caixa de texto estará disponível ).
* Tempo da pena a ser cumprida.

CADASTRO DO RESPONSÁVEL

Deve conter os seguintes tópicos:

* Nome 
* Endereço
* CPF
* Telefone
