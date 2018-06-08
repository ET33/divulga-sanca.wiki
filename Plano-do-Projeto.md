> **1.  Identificação**

1. Nome: DivulgaSanca

2. Equipe: Gabriel Cyrillo, Edylson, Rodrigo, André Seiti, Josué, Matheus Bernardes.

3. Data de Criação: 05/06/2018
<br />
<br />


> **2.  Introdução**

1.  &nbsp;&nbsp;&nbsp;O objetivo do programa é ajudar os novos estudantes a se familiarizar com o novo ambiente e poder facilmente encontrar seu evento de preferência e de forma prática, tanto com o aplicativo web como o mobile.

2.  &nbsp;&nbsp;&nbsp;O projeto tem como objetivo criar uma plataforma, onde o usuário será capaz de pesquisar por eventos de sua preferência. O produto contará com um sistema de tags, o qual os eventos da busca serão relacionados. O usuário terá uma página de perfil com suas respectivas tags, e poderá alterar as configurações de suas preferências. <br />
&nbsp;&nbsp;&nbsp;Haverá também uma página de busca personalizadas, podendo buscar por data, local, por tags, entre outros. Os eventos poderão ser relacionados a atividades da USP, atividades extracurriculares e festas, entre outros. Também irá atender aquelas pessoas que estão a procura de um evento com maior praticidade (com o sistema de tags). <br />
&nbsp;&nbsp;&nbsp;São muitos eventos ocorrendo em datas distintas, e nem todos estão informados deles, logo o aplicativo se caracteriza principalmente por juntar eventos de plataformas distintas em apenas uma, sendo assim seu principal atrativo. Dessa forma, a comunidade construída por trás desse aplicativo será baseada em pessoas afim de procurar seu evento de preferência com facilidade.
<br />
<br />
<br />


> **3. Matriz de Risco**

	

<table>
  <tr>
    <td>Risco</td>
    <td>Probabilidade</td>
    <td>Consequência</td>
  </tr>
  <tr>
    <td>Uso de nova tecnologia (firebase + PWA) desconhecida pela maioria da equipe</td>
    <td>30%</td>
    <td>Média</td>
  </tr>
  <tr>
    <td>Não ser possível implementar todas as funcionalidades</td>
    <td>50%</td>
    <td>Baixa-Média</td>
  </tr>
  <tr>
    <td>Tempo para implementar não abundante, e alguns inconvenientes que geraram atraso nos planos do projeto</td>
    <td>50%</td>
    <td>Média</td>
  </tr>
  <tr>
    <td>Menor tempo dedicado exclusivamente ao projeto, devido a necessidade de se dedicar a outras tarefas importantes</td>
    <td>70%</td>
    <td>Baixa</td>
  </tr>
  <tr>
    <td>Falta de interesse dos moradores de São Carlos para com o produto</td>
    <td>20%</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Perda de investimento e tutoria por parte da empresa tutora</td>
    <td>10%</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>A arquitetura do software não ser o suficiente para comportar a quantidade de usuários</td>
    <td>20%</td>
    <td>Média</td>
  </tr>
  <tr>
    <td>Software difícil de usar ou incompreensível para o usuário final</td>
    <td>10%</td>
    <td>Baixa</td>
  </tr>
</table>
<br />
<br />



> **4.  Organização do Projeto**

**Cronograma**:

Os sprints serão divididos em ordem de dependência, de acordo com as estórias do usuário e seguindo o cronograma estipulado pela matéria.

1. Planejamento geral do projeto: 19/05 à 05/06

2. Sprint 0 - estórias relacionadas ao web scraping: de 05/06 à 12/06

3. Sprint 1 - estórias relacionadas a criação e utilização de tags de interesse: de 12/06 à 19/06

4. Sprint 2 - estórias relacionadas a criação e utilização da conta do usuário: de 19/06 à 26/06

5. Sprint 3 - estórias relacionadas a utilização e incrementação de eventos: de 26/06 à 03/07

6. Apresentação do projeto final: 06/07

**Organização da Equipe**:

* PO: Gabriel Cyrillo;

* Scrum Master: Edylson;

* Desenvolvedores: André, Josué, Rodrigo e Matheus;
<br />
<br />


> **5.  Conclusão**

1. **Recursos utilizados**: para o web scraping, será utilizado do lado do servidor um script em Python 3 com a biblioteca BeautifulSoup 4 para o processamento e análise do HTML fonte. Funcionalidades de autenticação, armazenamento e busca serão implementadas por cima do Firebase. Outras funcionalidades relacionadas ao front-end serão implementadas com ferramentas tradicionais de desenvolvimento web: Javascript, CSS e HTML puros. Para o controle de versão e organização dos artefatos gerados pelo uso do método ágil, será utilizado principalmente o Github como ferramenta centralizadora do projeto. Para a portabilidade do projeto e controle das suas dependências será utilizado Docker.

2. **Resultados esperados**: É esperado que o projeto esteja de acordo com o escopo previamente estabelecido para os moradores de São Carlos e que estes possam ter amplo acesso aos eventos ocorrendo na cidade. Também é esperado que o site seja acessível e intuitivo, de forma que o seu uso seja simples, direto e de acordo com os objetivos do usuário.

3. **Recursos para monitoramento**: para o acompanhamento das atividades será utilizado as marcações de atividade de cada um dos desenvolvedores no github. Além disso, o mentor da empresa de apoio ao projeto (Bruno, Arquivei) servirá como guia para a detecção e resolução para questões de planejamento e implementação do software.
