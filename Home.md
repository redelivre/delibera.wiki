O Delibera é um plugin para [WordPress](http://wordpress.org) para democracia online. Ele permite a discussão e deliberação de encaminhamentos relacionados a uma pauta por uma comunidade de usuários.

Inspirado em conceitos de redes sociais e outras mídias digitais, tão amplamente apropriadas pela sociedade atual, o Delibera é feito para que pessoas possam interagir, trocar conteúdo e tomar decisões acerca dos assuntos de interesse para todo tipo de organização ou evento, potencializando o ambiente virtual para a transformação do mundo real.

Ele funciona em quatro momentos:

* Criação de pautas
* Discussão das pautas e apresentação das propostas de encaminhamento
* Sistematização dos encaminhamentos
* Votação dos encaminhamentos

O Delibera é ideal para quaisquer grupos de pessoas que precisem tomar decisões coletivas. Conselhos deliberativos, assembleias de condomínio, associações de bairro, movimentos sociais, coletivos, partidos políticos, mandatos, organizações colaborativas e governos.

### Instalação

* Baixe e descompacte o [arquivo](https://github.com/ethymos/delibera/archive/stable.zip) da última versão do Delibera.
* Renomeie a pasta _src_ para _delibera_ e mova ela para dentro da pasta _plugins_ da sua instalação do WordPres.
* Na interface de administração do WordPress, na página de plugins, ative o plugin Delibera

### Configuração do plugin

Na interface de administração do Wordpress existem duas páginas para configurar o plugin do Delibera.

Na página "Configurações do Plugin" (ver screenshot abaixo) você pode definir o comportamento geral do plugin.

![Página de configuração do plugin](https://raw.github.com/ethymos/delibera/master/img/configuracoes.png)

Abaixo uma explicação das opções da página de configurações:

* _Tema_: Permite a escolha do tema da interface de exibição das pautas. O plugin vem com dois temas disponíveis. O tema "default" e o tema "hacklab", o segundo tema foi criado seguindo o design do tema TwentyTwelve.
* _Habilitar a criação de pautas pelo front-end_: Se está opção estiver habilitada, qualquer usuário do sistema poderá criar pautas através da interface pública. Caso contrário, apenas os representantes podem criar pautas pela interface de administração.
* _Representante define prazos_: Se está opção estiver habilitada, os representantes poderão definir os prazos de cada etapa do ciclo de vida de uma pauta individualmente. Caso contrário, as pautas utilizarão os prazos definidos globalmente para cada etapa.
* _É necessário validação das pautas_: Se está opção estiver habilitada, as pautas tem que ser validadas 
por um número mínimo de usuários antes de entrarem em discussão.
* _Mínimo de validações para uma pauta_: Define o número mínimo de usuários que precisam validar uma pauta para que ela entre em discussão.
* _Dias para validação da pauta_: Quantos dias dura a etapa de validação de uma pauta.
* _Dias para discussão da pauta_: Quantos dias dura a etapa de discussão de uma pauta
* _Dias para votação de encaminhamentos_: Quantos dias dura a etapa de votação de uma pauta.
* _Dias para novo prazo_: Define o novo prazo automático, caso o prazo de uma das etapas de uma pauta tenha sido atingido sem que uma condição seja resolvida. Por exemplo, se o prazo de discussão de uma pauta acabar e nenhum encaminhamento tiver sido proposto pelos usuários.
* _Necessário relatoria da discussão das pautas_: Se está opção estiver habilitada, após a conclusão da etapa de discussão de uma pauta, ela entra em relatoria. Nesta etapa, os relatores irão organizar os encaminhamentos propostos antes da votação. Eles podem por exemplo identificar encaminhamentos que foram marcados como opinião ou o contrário e juntar encaminhamentos semelhantes em um só. Caso a opção não esteja habilitada, após a discussão uma pauta segue direto para votação.
* _Prazo para relatoria_: Quantos dias dura a etapa de relatoria de uma pauta.
* _Limitar o tamanho do comentário visível_: Se está opção estiver habilitada, limita o número de caracteres exibidos para cada comentário (opinião ou encaminhamento) na página de uma pauta. O comentário será cortado de acordo com o número máximo e será exibido um botão para ver a versão completa.
* _Número máximo de caracteres exibidos por comentário_: O número máximo de caracteres exibidos para cada comentário caso a opção acima esteja habilitada.
* _Título da página de listagem de pautas e da página de uma pauta_: O título exibido na página que lista todas as pautas e na página individual de uma pauta.

Na página "Notificações" é possível definir quais mensagens os usuários devem receber por e-mail para cada uma das etapas de uma pauta, bem como qual será o título e o texto de cada uma dessas mensagens.

Ainda na interface de administração, no menu _Aparência -> Menus_ existe um meta box para adicionar um link no menu para a página do Delibera que lista todas as pautas. Se este meta box não estiver aparecendo, clique em "Opções de tela" e marque a opção "Delibera". Veja o screenshot abaixo.

![Como adicionar um link para o Delibera no menu do WordPress](https://raw.github.com/ethymos/delibera/master/img/menus.png)

### Criação de pautas

No Delibera é possível criar pautas de duas maneiras. Se a opção correspondente estiver habilitada, usuários do WordPress podem criar pautas através da interface pública clicando no link "Criar uma nova pauta" que aparece no canto superior esquerdo na página que lista as pautas. Além disso, os usuários com permissão podem criar ou editar pautas pela interface de administração na opção "Pautas" no menu.

Uma pauta funciona de maneira semelhante a um post. Tendo a mais somente os intervalos de duração de cada um dos estágios e a quantidade de validações necessárias para que seja aprovada e entre em discussão. Para facilitar testes com o Delibera, existe na página que lista as pautas na interface de administração um botão "Forçar fim de prazo" para cada pauta. Este botão permite mudar a etapa de uma pauta sem precisar esperar o fim do prazo determinado.

### Ciclo de vida de uma pauta

Uma pauta quando criada entra primeiro em validação (se esta opção estiver habilitada). Neste estágio os usuários votam para decidir se está pauta deve ou não entrar em discussão. Uma vez atingido o número requisitado de validações ela entra automaticamente em discussão.

Em uma pauta em discussão os usuários podem criar novos comentários que podem ser uma opinião ou então uma proposta de encaminhamento. Após o fim do prazo da discussão ela segue diretamente para votação dos encaminhamentos ou então, se a opção de relatoria estiver habilitada, um relator deve revisar os encaminhamentos e escolher quais devem seguir para votação. O relator pode nessa fase criar novos encaminhamentos com base em mais de um proposto pelos usuários.

Por fim, os usuários votam nos encaminhamentos preferidos e ao fim do prazo a pauta é concluída e os encaminhamentos são exibidos ordenados pelo número de votos.

Abaixo um printscreen da página que lista as pautas na interface pública. Nela é possível ver todas as pautas ou então filtrar as pautas por etapa ou então tema.

![Listagem de pautas na interface pública](https://raw.github.com/ethymos/delibera/master/img/pautas.png)