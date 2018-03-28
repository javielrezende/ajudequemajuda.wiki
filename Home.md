![SENAC](https://github.com/javielrezende/ajudequemajuda/blob/master/arquivos/logo_senac.png)  
  
# AjudeQuemAjuda  
## Facilitando Doações  
Sistema que cadastrará pessoas e instituições filantrópicas, dando uma maior visibilidade às suas ações e necessidades.  
  
***  
  
## Aluno  
Roger Javiel Rezende  
javielrezende@gmail.com  
  
***  
  
## Orientador  
Professor Mestre Angelo Gonçalves da Luz  
  
***  
  
## Motivação / Justificativa  
Por um lado, a crise financeira bate à porta de instituições e organizações que têm projetos sociais em andamento. Os espaços recebem cada vez menos voluntários, e as doações se tornam mais raras. Muitas vezes, quando o telefone toca, do outro lado está um colaborador avisando que vai reduzir ou até mesmo cessar as contribuições.
Por outro lado, passar algumas horas em um asilo, dar um prato de comida, repassar as roupas que não usa, dedicar um tempo de carinho a crianças doentes, emprestar o ouvido a quem precisa falar, ser um doador de sangue, de dinheiro, etc. A vida se torna mais completa quando indivíduos, empresas, governos e organizações da sociedade civil (ONGs) praticam a doação em favor da dignidade humana e formam cidadãos conscientes da necessidade do outro.
Muitas vezes temos algo para doar mas não sabemos como destinar. Existem pessoas, grupos e empresas que fazem isso, mas temos dificuldade em descobrir onde elas estão e o que estão precisando.
A partir das necessidades apontadas, surgiu a proposta do Sistema AjudeQuemAjuda, que visa mostrar onde estão localizadas essas pessoas, grupos e empresas e mostrará o que precisam.  
  
***  
   
## Objetivos  
Esta seção irá abordar o Objetivo Geral e os Objetivos Específicos.  
  
### Objetivo Geral  
O objetivo geral do trabalho é desenvolver um sistema que irá cadastrar indivíduos, grupos de pessoas e empresas filantrópicas de modo que suas necessidades se tornem mais visíveis captando mais recursos para as doações.  

### Objetivos Específicos  
* Estudar linguagens referentes ao projeto  
* Modelar diagrama ER  
* Estudar sobre controles de acesso  
* Estudar sobre autenticação e interação com redes sociais  
* Estudar api do google maps
* Modelar layout do Sistema  
* Escrever o relatório  
* Desenvolver o Sistema  

***

## Levantamento de Requisitos  
As técnicas utilizadas para o levantamento de requisitos foram entrevista e observação. A seguir serão listados os Requisitos Funcionais e os Requisitos Não-Funcionais.  

### Requisitos Funcionais  
* Gerenciar empresas(Criar, editar e excluir)  
   O sistema permitirá cadastrar, editar e excluir novas empresas  
* Gerenciar campanhas(Criar, editar e excluir)  
   O sistema permitirá cadastrar, editar e excluir novas campanhas  
* Gerenciar usuários(Criar, editar e excluir)  
   O sistema permitirá cadastrar, editar e excluir novos usuários  
* Apresentar informações referentes às empresas filantrópicas e suas campanhas  
   O sistema mostrará as informações de todas as empresas cadastradas e também suas campanhas  
* Disponibilizar a possibilidade de compartilhar a campanha no Facebook  
   Tanto o usuário quanto as empresas poderão compartilhar as campanhas pelo Facebook  
* Enviar informações da campanha via e-mail  
   As empresas poderão enviar campanhas para usuários cadastrados  
* Possibilitar que o usuário marque interesse na campanha  
   Os usuários poderão marcar interesse nas campanhas para acompanhá-las  
* Possibilitar que campanhas possam ter curtidas e comentários  
   Os usuários poderão curtir e comentar sobre as campanhas qualificando as empresas  
* Gerar relatórios para empresas sobre doações recebidas  
   As empresas poderão alimentar o sistema  obtendo relatórios sobre doações recebidas  
* Disponibilizar o mapa de Pelotas com as empresas cadastradas  
   Os usuários do sistema poderão ver o mapa de Pelotas com as empresas cadastradas  
* Disponibilizar galeria de imagens com doações recebidas  
   As empresas poderão enviar fotos de doações recebidas para o sistema  

### Requisitos Não-Funcionais  
* Sistema precisará de acesso à internet  
* Apenas o administrador do sistema e as empresas filantrópicas poderão gerar relatórios de doações  
* Usará api do Google Maps  
* Colocar as necessidades urgentes das Empresas como destaque  
* A interface deverá ser fácil de ser entendida pelo usuário  

***

## Cronograma  

|                                                  | Mar | Abr | Mai | Jun | Jul | Ago | Set | Out | Nov | Dez |  
| :----------------------------------------------- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |  
| Estudar linguagens de programação                |  O  |  O  |  O  |     |     |     |     |     |     |     |  
| Atualizar o git                                  |  O  |  O  |  O  |  O  |  O  |  O  |  O  |  O  |  O  |  O  |  
| Estudar controles de acesso                      |     |     |     |     |  O  |  O  |     |     |     |     |  
| Estudar autenticação com redes sociais           |     |     |     |     |     |  O  |  O  |  O  |     |     |  
| Estudar interação com redes sociais              |     |     |     |     |     |  O  |  O  |  O  |     |     |  
| Estudar api do google maps                       |     |     |     |     |     |     |     |  O  |  O  |     |  
| Modelar layout do sistema                        |     |     |  O  |  O  |     |     |     |     |     |     |  
| Escrever o relatório                             |     |     |     |     |     |  O  |  O  |  O  |  O  |  O  |  
| Programar as telas e funcionalidades  do sistema |     |     |  O  |  O  |  O  |  O  |  O  |  O  |  O  |  O  |  
| Implementar autenticação do usuário              |     |     |  O  |  O  |  O  |     |     |     |     |     |  
| Implementar o crud das empresas                  |     |     |  O  |  O  |  O  |     |     |     |     |     |  
| Implementar o crud dos usuários                  |     |     |  O  |  O  |  O  |     |     |     |     |     |  
| Implementar o crud de campanhas                  |     |     |  O  |  O  |  O  |     |     |     |     |     |  
| Programar controles de acesso                    |     |     |     |     |  O  |  O  |     |     |     |     |  
| Programar autenticação com redes sociais         |     |     |     |     |     |  O  |  O  |  O  |     |     |  
| Programar interação com redes sociais            |     |     |     |     |     |  O  |  O  |  O  |     |     |  
| Programar api do google maps                     |     |     |     |     |     |     |     |  O  |  O  |     |  

Legenda:  
* X -> Concluído  
* O -> Em andamento  
* ! -> Atrasado  