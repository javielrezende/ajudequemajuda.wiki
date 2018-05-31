![SENAC](https://github.com/javielrezende/ajudequemajuda/blob/dev/arquivos/Senac/logo_senac.png)  
  
# AjudeQuemAjuda  
## Sistema que facilita doações  
Sistema que cadastrará **indivíduos**, **grupos** e **entidades filantrópicas**, dando uma **maior visibilidade** às suas ações e necessidades.  
  
***  
  
## Aluno  
Roger Javiel Rezende  
javielrezende@gmail.com  
  
***  
  
## Orientador  
Professor Mestre Angelo Gonçalves da Luz  
  
***  
  
## Motivação / Justificativa  
As dificuldades no Brasil e no mundo estão cada vez maiores. Muitas pessoas desempregadas, falta de recursos para manter o básico de dentro de casa, como alimentação e higiene. Desta forma o número da população que necessita de doações aumenta conforme as dificuldades que o País passa. Deste ponto passa-se a pensar de que forma pode-se ajudar aos mais necessitados. A palavra que pode ser empregada é a Filantropia ("amor à humanidade" em grego) que é o ato de ajudar o próximo, seja com doações de roupas, alimento, tempo, conhecimento ou dinheiro. A doação de recursos financeiros é de grande importância para organizações sem fins lucrativos.
A crise financeira também bate à porta de instituições e organizações que têm projetos sociais em andamento. Os espaços recebem cada vez menos voluntários, e as doações se tornam mais raras. Muitas vezes, quando o telefone toca, do outro lado está um colaborador avisando que vai reduzir ou até mesmo cessar as contribuições.
Passar algumas horas em um asilo, dar um prato de comida, repassar as roupas que não usa, dedicar um tempo de carinho a crianças doentes, emprestar o ouvido a quem precisa falar, ser um doador de sangue, de dinheiro, etc. A vida se torna mais completa quando indivíduos, empresas, governos e organizações da sociedade civil (ONGs) praticam a doação em favor da dignidade humana e formam cidadãos conscientes da necessidade do outro.
Muitas vezes, tem-se algo para doar mas não sabe-se como destinar. Existem pessoas, grupos e entidades filantrópicas que fazem isso, mas tem-se dificuldade em descobrir onde elas estão e o que estão precisando. Ser um doador é estimular e reconhecer a importância desse trabalho para toda a sociedade.
A partir das necessidades apontadas, surgiu a proposta do Sistema AjudeQuemAjuda, que visa mostrar onde estão localizados esses indivíduos, grupos e entidades e mostrará o que precisam.  
  
***  
   
## Objetivos  
Esta seção irá abordar o Objetivo Geral e os Objetivos Específicos.  
  
### Objetivo Geral  
O objetivo geral do trabalho é desenvolver um sistema que irá cadastrar indivíduos, grupos e entidades filantrópicas de modo que suas necessidades se tornem mais visíveis captando mais recursos para as doações.  

### Objetivos Específicos  
A seguir serão listados os objetivos específicos do projeto.  

* **Estudar linguagens referentes ao projeto**  
* **Atualizar o git**  
* **Integrar com Travis CI**  
* **Integrar com o Heroku**  
* **Modelar diagrama ER**  
* Estudar sobre controles de acesso  
* Escrever artigo  
* Estudar sobre autenticação com redes sociais  
* Estudar sobre interação com redes sociais  
* Estudar api do google maps
* Modelar layout do Sistema  
* Escrever o relatório  
* Programar telas e funcionalidades do sistema  
* **Implementar autenticação do usuário**  
* **Implementar o crud das entidades**  
* **Implementar o crud dos usuários**  
* Implementar o crud de campanhas 
* Implementar o crud de eventos 
* Programar controles de acesso  
* Programar autenticação com redes sociais  
* Programar interação com redes sociais  
* Programar api do Google maps  

***

## Diagrama de Casos de Uso  
A seguir será mostrado o diagrama de casas de uso.  

![Caso de Uso](https://github.com/javielrezende/ajudequemajuda/blob/dev/arquivos/Casos%20de%20uso/casoUso2.png) 

***

## Diagrama ER  
A seguir será mostrado o diagrama entidade relacionamento.  

![ER](https://github.com/javielrezende/ajudequemajuda/blob/dev/arquivos/ER/er3_png.png)

***

## Levantamento de Requisitos  
As técnicas utilizadas para o levantamento de requisitos foram entrevista e observação. A seguir serão listados os Requisitos Funcionais e os Requisitos Não-Funcionais.

### Requisitos Funcionais  
Os requisitos funcionais serão:  

* Gerenciar entidades(Criar, editar e excluir)  
   O sistema permitirá cadastrar, editar e excluir novas entidades  
* Gerenciar campanhas(Criar, editar e excluir)  
   O sistema permitirá cadastrar, editar e excluir novas campanhas  
* Gerenciar usuários(Criar, editar e excluir)  
   O sistema permitirá cadastrar, editar e excluir novos usuários  
* Gerenciar eventos(Criar, editar e excluir)  
   O sistema permitirá que entidades cadastrem, editem e excluam eventos para entrega de algum benefício ao próximo  
* Possibilitar que campanhas possam ter data para fim ou serem contínuas  
   O sistema possibilitará que cadastre campanhas sem data final ou com previsão de término  
* Apresentar informações referentes às entidades filantrópicas e suas campanhas  
   O sistema mostrará as informações de todas as entidades cadastradas e também suas campanhas  
* Possibilitar que o usuário indique o que doou, a quantidade e para qual a campanha  
   O usuário poderá informar ao sistema sua doação  
* Possibilitar que a entidade receba informações de recebimento de doações e marque como fidedigna  
   A entidade receberá uma mensagem de recebimento de doações e poderá marcar como verdadeira ou não  
* Disponibilizar a possibilidade de compartilhar e curtir a campanha no Facebook  
   Tanto o usuário quanto as entidades poderão compartilhar e curtir as campanhas no Facebook  
* Enviar informações da campanha via e-mail  
   As entidades poderão enviar campanhas para usuários cadastrados  
* Possibilitar que o usuário marque interesse na campanha  
   Os usuários poderão marcar interesse nas campanhas para acompanhá-las  
* Possibilitar que campanhas possam ter curtidas no sistema(Não é atrelado ao Facebook)  
   Os usuários poderão curtir as campanhas que acharem interessantes  
* Possibilitar que entidades possam ter curtidas e comentários no sistema(Não é atrelado ao Facebook)  
   Os usuários poderão curtir e comentar sobre as entidades qualificando-as  
* Disponibilizar o mapa de Pelotas com as entidades cadastradas  
   Os usuários do sistema poderão ver o mapa de Pelotas com as entidades cadastradas  
* Disponibilizar galeria de imagens com doações recebidas  
   As entidades poderão enviar fotos de doações recebidas para o sistema  

### Requisitos Não-Funcionais  
Os requisitos não-funcionais serão:  

* Sistema precisará de acesso à internet  
* Apenas o administrador do sistema e as entidades filantrópicas poderão gerar relatórios  
* Apenas o administrador poderá criar e excluir o cadastro de entidades  
* Visitantes sem cadastro poderão solicitar a abertura de cadastro como entidade  
* Usuário ao marcar interesse na campanha terá informações na tela inicial  
* O usuário poderão curtir e fazer comentários sobre entidades após receber a confirmação da doação  
* Usuário poderá optar por não receber e-mail sobre campanhas  
* Usará api do Google Maps  
* Colocar as necessidades urgentes das entidades como destaque  
* A interface deverá ser fácil de ser entendida pelo usuário  

***

## Tecnologias  
As tecnologias utilizadas no sistema serão listadas a seguir.  

* Framework PHP Back-end [Laravel](https://laravel.com/)  
* Framework Front-end [Bootstrap](https://getbootstrap.com/)  
* Biblioteca JS [jQuery](https://jquery.com/)  
* Pré-processador de CSS [Sass](https://sass-lang.com/)  
* Automatizador de tarefas Front-end [Gulp](https://gulpjs.com/)  
* Integração contínua com [Travis CI](https://travis-ci.org/)  
* Deploy com [Heroku](https://www.heroku.com/)  

![Laravel](https://github.com/javielrezende/ajudequemajuda/blob/dev/arquivos/Tecnologias/redimensionado/laravel.png)
![Bootstrap](https://github.com/javielrezende/ajudequemajuda/blob/dev/arquivos/Tecnologias/redimensionado/bootstrap.png)
![jQuery](https://github.com/javielrezende/ajudequemajuda/blob/dev/arquivos/Tecnologias/redimensionado/jquery.png)
![JavaScript](https://github.com/javielrezende/ajudequemajuda/blob/dev/arquivos/Tecnologias/redimensionado/js.png)
![Sass](https://github.com/javielrezende/ajudequemajuda/blob/dev/arquivos/Tecnologias/redimensionado/sass.png)
![Gulp](https://github.com/javielrezende/ajudequemajuda/blob/dev/arquivos/Tecnologias/redimensionado/gulp.png)
![Travis CI](https://github.com/javielrezende/ajudequemajuda/blob/dev/arquivos/Tecnologias/redimensionado/TravisCI.png)
![Heroku](https://github.com/javielrezende/ajudequemajuda/blob/dev/arquivos/Tecnologias/redimensionado/heroku.png)

***

## Cronograma  

|                                                  | Mar | Abr | Mai | Jun | Jul | Ago | Set | Out | Nov | Dez |  
| :----------------------------------------------- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |  
| Estudar linguagens de programação                |  O  |  O  |  X  |     |     |     |     |     |     |     |  
| Atualizar o git                                  |  O  |  O  |  O  |  O  |  O  |  O  |  O  |  O  |  O  |  O  |  
| Integrar com Travis CI                           |     |  X  |     |     |     |     |     |     |     |     |  
| Integrar com o Heroku                            |     |  X  |     |     |     |     |     |     |     |     |  
| Modelar diagrama ER                              |     |  O  |  X  |     |     |     |     |     |     |     |  
| Estudar controles de acesso                      |     |     |     |     |  O  |  O  |     |     |     |     |  
| Escrever artigo                                  |     |     |     |     |  O  |  O  |  O  |  O  |  O  |  O  |  
| Estudar autenticação com redes sociais           |     |     |     |     |     |  O  |  O  |  O  |     |     |  
| Estudar interação com redes sociais              |     |     |     |     |     |  O  |  O  |  O  |     |     |  
| Estudar api do google maps                       |     |     |     |     |     |     |     |  O  |  O  |     |  
| Modelar layout do sistema                        |     |     |  O  |  O  |     |     |     |     |     |     |  
| Escrever o relatório                             |     |     |  O  |     |     |     |     |     |     |     |  
| Programar as telas e funcionalidades  do sistema |     |     |  O  |  O  |  O  |  O  |  O  |  O  |  O  |  O  |  
| Implementar autenticação do usuário              |     |     |  X  |     |     |     |     |     |     |     |  
| Implementar o crud das entidades                 |     |     |  O  |  X  |     |     |     |     |     |     |  
| Implementar o crud dos usuários                  |     |     |  O  |  X  |     |     |     |     |     |     |  
| Implementar o crud de campanhas                  |     |     |  O  |  O  |     |     |     |     |     |     |  
| Implementar o crud de eventos                    |     |     |  O  |  O  |     |     |     |     |     |     |  
| Programar controles de acesso                    |     |     |     |     |  O  |  O  |     |     |     |     |  
| Programar autenticação com redes sociais         |     |     |     |     |     |  O  |  O  |  O  |     |     |  
| Programar interação com redes sociais            |     |     |     |     |     |  O  |  O  |  O  |     |     |  
| Programar api do google maps                     |     |     |     |     |     |     |     |  O  |  O  |     |  

Legenda:  
* X -> Concluído  
* O -> Em andamento / Previsto  
* ! -> Atrasado  