Agora, vamos começar a editar o conteúdo do site.

#Admin
O Lektor possui uma área administrativa que facilita a edição dos dados dinâmicos do site. Para acessá-lo, basta clicar no ícone de lápis no canto superior direito do browser.

![Ícone Editar](https://s31.postimg.org/jd3pm2mh7/Captura_de_tela_de_2016_07_10_19_12_04.png)

Pronto! Você agora pode navegar pelo admin do Lektor.

![Admin do Lektor](https://s32.postimg.org/d7llusvqd/Captura_de_tela_de_2016_07_10_19_14_00.png)

Também é possível editar o conteúdo do site manuseando diretamente o arquivo _content/contents.lr_, __mas não é recomendado__. 

##Editando Data do próximo encontro
Para editar a data da próxima edição, basta editarmos o campo _Data_.

![Editando a data da próxima edição](https://s32.postimg.org/bw0knzf45/Captura_de_tela_de_2016_07_10_19_25_12.png)

##Editando Local
Para editar o próximo local do evento, basta editar os valores dos campos:
- Local: Corresponde ao nome da instituição que irá receber a edição do evento (ex: Infnet, SENAC, etc.).
- Endereço: Logradouro da instituição que irá receber o evento.
- Cidade: Cidade onde a instituição está localizada.
- Bairro: Bairro onde a instituição está localizada.

![Editando o local do evento](https://s32.postimg.org/tho4n5eut/Captura_de_tela_de_2016_07_10_19_16_45.png)

A seção _Localização_ exibe um mapa. Essa seção somente é exibida quando o campo _Local_ é preenchido, porém para que o mapa seja carregado corretamente é preciso que __todas as informações sobre o local estejam preenchidas corretamente__.

![Seção Localização](https://s31.postimg.org/5id88vcjv/Captura_de_tela_de_2016_07_10_19_32_04.png)

##Editando link de Inscrições
Para configurar as inscrições, basta preencher o campo _Inscrições_ com o link que irá redirecionar para as inscrições do evento.

![Inscrições](https://s31.postimg.org/6yd9b0qor/Captura_de_tela_de_2016_07_10_19_35_13.png)

Quando este campo não é preenchido, o botão de inscrições exibe apenas um texto informativo.

![Botão de inscrições](https://s32.postimg.org/jegenxkkl/Captura_de_tela_de_2016_07_10_19_37_50.png)

##Editando link de Call for papers
Para configurar o Call for papers, basta preencher o campo _Call for Papers_ com o link que irá redirecionar para as submissões de atividades para o evento.

![Call for papers](https://s32.postimg.org/z42kkszkl/Captura_de_tela_de_2016_07_10_19_49_13.png)

A seção _Palestras_ somente é exibida quando o campo _Call for Papers_ é preenchido ou quando é informado algum palestrante.

![Seção call for papers com link de submissões](https://s32.postimg.org/67f0ol8qd/Captura_de_tela_de_2016_07_10_19_51_45.png)

##Adicionando atividades
O encontro pode possuir dois tipos de atividades: workshops e/ou palestras. __Antes de adicionar qualquer informação no admin dessas seções, copie as fotos dos instrutores e palestrantes para a pasta _content_ na raiz do projeto__. Para melhor exibição no layout, as fotos devem possuir a mesma medida de altura e largura.

###Workshops e Palestras
Para adicionar um workshop/palestra, basta clicar no botão _Add Block: Palestrante_ dentro da seção correspondente.

![Adicionando workshops](https://s31.postimg.org/j8gy9em7v/Captura_de_tela_de_2016_07_10_19_55_24.png)

####Gerenciando palestrantes
Para adicionar um palestrante para a atividade, é necessário informar os seguintes dados:
- Speaker talk: Título da palestra/workshop;
- Speaker name: Nome do palestrante;
- Speaker @: do palestrante;
- Speaker link: Link que redirecione ao palestrante (Ex: perfil de rede social, github, site pessoal, etc.)
- Speaker bio: Breve descrição da palestra;
- Speaker photo: Foto do palestrante. Este select irá carregar todas as fotos disponíveis na pasta _content_ na raiz do projeto.

![Adicionando palestrante](https://s31.postimg.org/68lm4dpdn/Captura_de_tela_de_2016_07_10_20_27_12.png)

Após adicionar um palestrante e clicar em _Save Changes_, a seção _Palestras_/_Workshop_ será atualizada.

![Seção atualizada](https://s31.postimg.org/3of4sfg23/Captura_de_tela_de_2016_07_10_20_34_34.png)

Também é possível excluir um palestrante adicionado ou reordenar a exibição dos palestrantes no site. Para isso basta utilizar os botões do canto superior do palestrante correspondente.

![Editando palestrante](https://s31.postimg.org/atx6qmcmz/Captura_de_tela_de_2016_07_10_20_39_17.png)

##Editando Agenda
Depois de contactar todos os palestrantes para definir tempo e ordem de apresentação, é hora de atualizar a agenda do evento.

![Adicionando atividade](https://s31.postimg.org/atx6qmcmz/Captura_de_tela_de_2016_07_10_20_39_17.png)

As atividades da agenda, devem ser adicionadas com as seguintes informações:
- Activity title: Título da palestra ou workshop;
- Activity local: Local onde a atividade irá acontecer (ex: Sala 501, Auditório 2, etc.);
- Activity schedule: Horário em que a atividade irá acontecer.

![Editando atividade](https://s32.postimg.org/yhszancmt/Captura_de_tela_de_2016_07_10_20_50_25.png)

Após clicar em _Save Changes_, a seção _Agenda_ será atualizada.

![Seção Agenda](https://s32.postimg.org/su1riduud/Captura_de_tela_de_2016_07_10_20_54_10.png)

##Editando Parceiros
Assim como para a adição de palestrantes, __antes de adicionar qualquer informação sobre parceiros, copie as fotos dos mesmos para a pasta _content_ na raiz do projeto__. 

![Adicionando parceiros](https://s32.postimg.org/5twmxex9x/Captura_de_tela_de_2016_07_10_21_01_09.png)

Os parceiros do evento, devem ser adicionados com as seguintes informações:
- Partner name: Nome do parceiro;
- Partner URL: Link que redirecione para o parceiro (website, perfil de rede social, etc.);
- Partner logo: Logo do parceiro previamente carregado na pasta _content_.

![Editando campos de parceiro](https://s32.postimg.org/bfybxheol/Captura_de_tela_de_2016_07_10_21_01_43.png)

Após clicar em _Save Changes_, a seção parceiro será atualizada.
![Seção Parceiros](https://s31.postimg.org/xgb8bldy3/Captura_de_tela_de_2016_07_10_21_05_16.png)

##Arquivando um evento passado
Para arquivar um evento, basta criar uma nova pasta em _content/events/<data-do-evento>_, seguindo o padrão das pastas existentes no diretório.

![Nova pasta para arquivar eventos](https://s32.postimg.org/5nnxetpyt/Captura_de_tela_de_2016_07_10_21_19_46.png)

Depois de criada a pasta, basta mover para a nova pasta criada os seguintes conteúdos da pasta _content_
- Fotos de parceiros
- Fotos de palestrantes
- contents.lr

![Arquivando evento](https://s32.postimg.org/5nnxetpyt/Captura_de_tela_de_2016_07_10_21_19_46.png)

Pronto! O evento antigo está arquivado e pode ser acessado através do menu _Edições Anteriores_.

![Edições anteriores](https://s31.postimg.org/rfo3shnl7/Captura_de_tela_de_2016_07_10_21_25_49.png)