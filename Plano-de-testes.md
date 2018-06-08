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
| Condições de entrada | Classes válidas | Classes inválidas |
| -------------------- | --------------- | ----------------- |
| aaa                  | as              | assad             |
| aaa                  | as              | assad             |

#### Casos de teste
| Entrada | Saída Esperada | Válida? |
| ------- | -------------- | ------- |
| `aaa`   | `foo`          | :+1:    |
| `aaa`   | `error`        | :-1:    |

### Sistema para criação das tags
#### Condições
| Condições de entrada | Classes válidas | Classes inválidas |
| -------------------- | --------------- | ----------------- |
| comprimento do nome C| `0 < C < 30`    | `C = 0` `C > 30`  |
| unicidade            | nome único      | nome repetido     |

#### Casos de teste
| Entrada | Saída Esperada | Válida? |
| ------- | -------------- | ------- |
| `aaa`   | `foo`          | :+1:    |
| `aaa`   | `error`        | :-1:    |

### Atribuição automática das tags para eventos
#### Condições
| Condições de entrada | Classes válidas | Classes inválidas |
| -------------------- | --------------- | ----------------- |
| URL                  | do ICMC         | Não ICMC          |
| aaa                  | as              | assad             |

#### Casos de teste
| Entrada | Saída Esperada | Válida? |
| ------- | -------------- | ------- |
| `aaa`   | `foo`          | :+1:    |
| `aaa`   | `error`        | :-1:    |

### Armazenamento de dados do usuário
#### Condições
| Condições de entrada | Classes válidas | Classes inválidas |
| -------------------- | --------------- | ----------------- |
| aaa                  | as              | assad             |
| aaa                  | as              | assad             |

#### Casos de teste
| Entrada | Saída Esperada | Válida? |
| ------- | -------------- | ------- |
| `aaa`   | `foo`          | :+1:    |
| `aaa`   | `error`        | :-1:    |

### Recomendação de eventos baseados em tags do usuário
#### Condições
| Condições de entrada           | Classes válidas                                | Classes inválidas          |
| ------------------------------ | ---------------------------------------------- | -------------------------- |
| Tag do evento recomendado      |  Tag pertence ao conjunto de tags T do usuário | Tag não pertence a T       |
| Data do evento                 |  Data do evento maior ou igual a data atual D  | Data do evento menor a D   | 

#### Casos de teste
| Entrada               | Saída Esperada         | Válida? |
| --------------------- | ---------------------- | ------- |
| #palestra, 10/06/2018 |  Válido                | :+1:    |
| #workshop, 05/05/2018 | Data inválida          | :-1:    |
|#show, 10/07/2018      | Tag inválida           | :-1:    |

## Conclusão
Utilização de planilhas para monitoramento dos testes, ou possivelmente [Katalon](https://www.katalon.com)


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
| Condições de entrada | Classes válidas | Classes inválidas |
| -------------------- | --------------- | ----------------- |
| aaa                  | as              | assad             |
| aaa                  | as              | assad             |

#### Casos de teste
| Entrada | Saída Esperada | Válida? |
| ------- | -------------- | ------- |
| `aaa`   | `foo`          | :+1:    |
| `aaa`   | `error`        | :-1:    |

### Sistema para criação das tags
#### Condições
| Condições de entrada | Classes válidas | Classes inválidas |
| -------------------- | --------------- | ----------------- |
| comprimento do nome C| `0 < C < 30`    | `C = 0` `C > 30`  |
| unicidade            | nome único      | nome repetido     |

#### Casos de teste
| Entrada | Saída Esperada | Válida? |
| ------- | -------------- | ------- |
| `aaa`   | `foo`          | :+1:    |
| `aaa`   | `error`        | :-1:    |

### Atribuição automática das tags para eventos
#### Condições
| Condições de entrada | Classes válidas | Classes inválidas |
| -------------------- | --------------- | ----------------- |
| aaa                  | as              | assad             |
| aaa                  | as              | assad             |

#### Casos de teste
| Entrada | Saída Esperada | Válida? |
| ------- | -------------- | ------- |
| `aaa`   | `foo`          | :+1:    |
| `aaa`   | `error`        | :-1:    |

### Armazenamento de dados do usuário
#### Condições
| Condições de entrada | Classes válidas | Classes inválidas |
| -------------------- | --------------- | ----------------- |
| aaa                  | as              | assad             |
| aaa                  | as              | assad             |

#### Casos de teste
| Entrada | Saída Esperada | Válida? |
| ------- | -------------- | ------- |
| `aaa`   | `foo`          | :+1:    |
| `aaa`   | `error`        | :-1:    |

### Recomendação de eventos baseados em tags do usuário
#### Condições
| Condições de entrada | Classes válidas | Classes inválidas |
| -------------------- | --------------- | ----------------- |
| aaa                  | as              | assad             |
| aaa                  | as              | assad             |

#### Casos de teste
| Entrada | Saída Esperada | Válida? |
| ------- | -------------- | ------- |
| `aaa`   | `foo`          | :+1:    |
| `aaa`   | `error`        | :-1:    |

## Conclusão
Utilização de planilhas para monitoramento dos testes, ou possivelmente [Katalon](https://www.katalon.com)


