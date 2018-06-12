## Identificação
Projeto: DivulgaSanca

Integrantes: André Seiti Caniza, Edylson Torikai, Gabriel Cyrillo dos Santos Cerqueira, Josué Grace Kabongo Kalala, Matheus Bernardes dos Santos, Rodrigo Anes Sena de Araújo

Data do documento: 07/06/18

## Introdução
Escopo:  Os testes serão majoritariamente para testes das funcionalidades principais, tendendo a testes manuais devido à falta de tempo (3 semanas). Não serão testados todas as features visuais, e bugs mínimos serão ignorados.

O Projeto será considerado sucesso, caso ele cumpra as seguintes funcionalidades, de acordo com o esperado:
- [ ] Lista corretamente todos os futuros eventos divulgados oficialmente pelos instsitutos do campus USP - São Carlos
- [ ] Classifica de forma parcial os eventos, dentro das categorias de eventos (tags) definidas pelo grupo (nós)
- [ ] Consegue buscar por eventos através de filtros
- [ ] Notifica no tempo esperado sobre a proximidade de eventos marcados como 'interesse'
- [ ] Possui integração funcional com o Google Calendar
- [ ] É responsivo para dispositivos móveis

## Planejamento para realização dos testes
### Passo a passo para começar a fase de testes
Sempre que uma funcionalidade for terminada, ela deve entrar na fase de testes, onde então será avaliada por algum outro integrante da equipe, que não tenha feito parte do desenvolvimento (dessa funcionalidade).
A linha para teste deverá ser a seguinte:
- Criar um Pull Request, descrevendo e destacando:
    - "O que é a funcionalidade?"
    - "Pra que ela serve?"
    - "Para quem ela foi feita? (usuário, desenvolvedor, ...)"
- Descreva como utilizar a sua funcionalidade e o que ela deveria fazer.
- Identifique o revisor/testador da funcionalidade.

### As funcionalidades a serem testadas:
1. Busca de eventos pelo web scraper
2. Sistema para criação das tags (não será disponibilizada, inicialmente)
3. Atribuição automática das tags para eventos
4. Armazenamento de dados do usuário (e-mail e tags relacionadas a ele)
5. Recomendação de eventos baseados em tags do usuário
6. Integração com Google Calendar ao demonstrar interesse num evento
7. Notificação dos eventos de interesse por proximidade de data (ou isso ou G. Calendar)
8. Popularidade de eventos
9. Avaliações de eventos

## Projeto de casos de teste
Casos de uso considerados
Geração de casos de teste (utilizar as técnicas de Particionamento em Classes de Equivalência e Análise do Valor Limite)

### Busca de eventos pelo web scraper
#### Condições
O Web Scraper deverá fazer uma varredura de eventos divulgados pelo sites institucionais do campus USP - São Carlos

_Obs.: A princípio o ICMC + Facebook, apenas_

1. Deve ser dado um link de uma página de eventos (listagem dos eventos)
2. O Web Scraper fará uma varredura, acessando os sites dos eventos listados
3. Irá classificar as tags de acordo com as funções do link original
4. O Web Scraper irá gerar um JSON contendo as informações relevantes:
    - Título
    - Descrição
    - Data
    - Local
    - Tags (classificado por ele)

#### Casos de teste
| Entrada | Saída Esperada | Válida?            |
| ------- | -------------- | ------------------ |
| `aaa`   | `foo`          | :heavy_check_mark: |
| `aaa`   | `error`        | :x:                |

### Sistema para criação das tags
#### Condições
| Condições de entrada  | Classes válidas | Classes inválidas |
| --------------------- | --------------- | ----------------- |
| comprimento do nome C | `0 < C < 30`    | `C = 0` `C > 30`  |
| unicidade             | nome único      | nome repetido     |

#### Casos de teste
| Entrada                              | Saída Esperada               | Válida?            |
| ------------------------------------ | ---------------------------- | ------------------ |
| `Acadêmico`                          | `Criado com sucesso`         | :heavy_check_mark: |
| `Acadêmico`                          | `Essa tag já existe`         | :x:                |
| `Uma tag desnecessariamente gigante` | `erro: Tag muito longa`      | :x:                |
| `C#`                                 | `Criado com sucesso`         | :heavy_check_mark: |
| ``                                   | `a tag não pode estar vazia` | :x:                |
| `C`                                  | `Criado com sucesso`         | :heavy_check_mark: |
| `000000000000000000000000000000`     | `Criado com sucesso`         | :heavy_check_mark: |
| `@#$%[]\`                            | `Criado com sucesso`         | :heavy_check_mark: |


### Atribuição automática das tags para eventos

#### Condições
| Cenário | Comportamento Esperado |
| ------- | -------------- |
| URL sem destino   |  programa inválido |
| URL em "https://www.icmc.usp.br/eventos/"   |  retorna a tag marcada na página |
| URL de site externo ao icmc   |  percorre o site em busca de palavras chaves e estima a tag |

### Armazenamento de dados do usuário
#### Condições
| Condições de entrada            | Classes válidas                                   | Classes inválidas            |
| ------------------------------- | ------------------------------------------------- | ---------------------------- |
| Nome completo do usuário        | String S com tamanho max = 20  e não vazia.       | S > 20 ou S = 0              |
| Username do usuário             | String S com tamanho max = 10, não vazia e único  | S > 10  ou S = 0 ou existente|  
| Conjunto T de no mínimo 3 tags  | T >= 3                                            | T < 3                        |
| Email do usuário                | Respeita o formato F de email e único             | F inválido ou existente      |
   
#### Casos de teste
| Entrada                                                                  | Saída Esperada            | Válida? |
| ----------------------------------------------------------------------   | ------------------------- | ------- |
| Aline Makambo, alineM@, #workshop,#palestra,#hackathon, alineM@gmail.com |  Cadastrado com sucesso!  | :heavy_check_mark:    |                                
| Alina Makambo, alineM@, #workshop,#gamenight,#maratona, alinaM@gmail.com |  Username existente!      | :x:    |                                                         | Aline Makasi, alMak@, #workshop,#gamenight,#maratona, alineM@gmail.com   |  Email existente          | :x:    |
| AlphaKengeYakoYimoko, alphino, #workshop,#gamenight,#maratona, alph@gmail.com | Tam do nome > 20 | :x:   |
| ,bakambo05, #workshop,#palestra,#hackathon, bakamb@gmail.com | Nome vazio | :x: |
| Bakambo, , #workshop,#palestra,#hackathon, bakamb@gmail.com | Username vazio | :x: |
| Bakambo, bakambo05 , ##workshop,#hackathon, bakamb@gmail.com | Número de tags < 3 | :x: |
| Mamado Bieno, mamabieo, #workshop,#palestra,#hackathon, mamado.gmail | Email inválido | :x: |

### Recomendação de eventos baseados em tags do usuário
#### Condições
| Condições de entrada           | Classes válidas                                | Classes inválidas          |
| ------------------------------ | ---------------------------------------------- | -------------------------- |
| Tag do evento recomendado      |  Tag pertence ao conjunto de tags T do usuário | Tag não pertence a T       |
| Data do evento                 |  Data do evento maior ou igual a data atual D  | Data do evento menor a D   |
 
 #### Casos de teste
| Entrada               | Saída Esperada         | Válida? |
| --------------------- | ---------------------- | ------- |
| #palestra, 10/06/2018 |  Válido                | :heavy_check_mark:    |
| #workshop, 05/05/2018 | Data inválida          | :x:    |
| #show, 10/07/2018     | Tag inválida           | :x:    |

### Integração com Google Calendar ao demonstrar interesse num evento
As datas dos eventos nos quais o usuário planejou ir são integradas com Google Calendar do usuário se ele tiver.
 
#### Condições
| Condições de entrada | Classes válidas | Classes inválidas |
| -------------------- | --------------- | ----------------- |
| Data D e hora H do evento interessado                     |    D > data atual           |  D < data atual      |
#### Casos de teste
Considerando a data atual = 11/06/18.

| Entrada               | Saída Esperada         | Válida? |
| --------------------- | ---------------------- | ------- |
| 10/06/18                      |  D ultrapassada                      | :x:    |
| 15/06/18                      |  Integrado                      | :heavy_check_mark:    |

### Notificação dos eventos de interesse por proximidade de data (ou isso ou G. Calendar)
Quando  a data de um evento no qual um usuário se interessou em ir está próxima, ele recebe uma notificação por e-mail/notificação relembrando-o. A proximidade do evento é definida pelo o usuário.

#### Condições
| Condições de entrada | Classes válidas | Classes inválidas |
| -------------------- | --------------- | ----------------- |
| Data do evento   DE                  | DE = DA + P                 | DE != DA + P                  |
| Data atual      DA               |   DA = data do sistema              |  DA != data do sistema                 |
| Proximidade P (em dias) | P >= 1 | P < 1 |

#### Casos de teste
| Entrada               | Saída Esperada         | Válida? |
| --------------------- | ---------------------- | ------- |
| DE = 10/07/18, DA = 11/06/18, P = 1                      |  Evento ultrapassado                      | :x:    |
| DE = 11/06/18, DA = 10/06/18, P = 1                      | Notifica                       | :heavy_check_mark:    |
| DE = 11/06/18, DA = 10/06/18, P = 2                      | Notificou há 1 dia                       | :heavy_check_mark:    |
| DE = 15/06/18, DA = 10/06/18, P = 2 | Não notifica | :heavy_check_mark: |

### Popularidade de eventos
Cada evento uma quantificação dos usuários interessados. Os mais populares seriam recomendados aos usuários do site por notificação/por e-mail. O evento é classificado como não popular, popular e bastante popular.

#### Condições
| Condições de entrada | Classes válidas | Classes inválidas |
| -------------------- | --------------- | ----------------- |
| No N de interessados                    | N >= 10                |    N < 10               |
#### Casos de teste
| Entrada               | Saída Esperada         | Válida? |
| --------------------- | ---------------------- | ------- |
|    N = 5                   |   Não popular                     | :heavy_check_mark:    |
|    N = 0                   |   Não popular                     | :heavy_check_mark:    |
|    N = 10                   | Popular                       | :heavy_check_mark:    |
| N = 20 | Bastante popular | :heavy_check_mark:|

### Avaliações de eventos
#### Condições
A avaliação será feita via a interface interface gráfica. O usuário poderá estrelas para o evento indo de ruim até excelente.

| Condições de entrada | Classes válidas | Classes inválidas |
| -------------------- | --------------- | ----------------- |
| Estrelas             | No de estrelas entre 0 e 5 |  No estrelas fora do intervalo de 1 a 5 |                 
   
#### Casos de teste
| Entrada               | Saída Esperada         | Válida? |
| --------------------- | ---------------------- | ------- |
| :star:                      | Não há saída                        | :heavy_check_mark:    |
| :star::star::star::star:                      |  Não há saída                      | :heavy_check_mark:    |
|                       | Não há saída                       | :heavy_check_mark:    |

## Conclusão
Utilização de planilhas para monitoramento dos testes, ou possivelmente [Katalon](https://www.katalon.com)
