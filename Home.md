O Delibera é um plugin para [WordPress](http://wordpress.org) para democracia online. Ele permite a discussão e deliberação de encaminhamentos relacionados a uma pauta por uma comunidade de usuários.

### Instalação

* Baixe e descompacte o [arquivo](https://github.com/ethymos/delibera/archive/1.0.zip) da última versão do Delibera.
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

Na página "Notificações" (http://delibera.hacklab.com.br/wp-admin/admin.php?page=delibera-notifications) é possível definir quais são as mensagens enviadas por e-mail para os usuários que estão acompanhando as pautas em cada um dos estágios.

### Criação de pautas

E por fim na página "Pautas" (http://delibera.hacklab.com.br/wp-admin/edit.php?post_type=pauta) é possível criar novas pautas ou editar aquelas que já existem. Uma pauta funciona de maneira semelhante a um post. Tendo a mais somente os intervalos de duração de cada um dos estágios e a quantidade de validações necessárias para que seja aprovada e entre em discussão.

Na página que lista as pautas (http://delibera.hacklab.com.br/pauta/) deixamos uma pauta para cada estágio. Mas sugiro que vocês também criem uma pauta e simulem todo o seu ciclo de vida. Para facilitar isso, na página de pautas na interface de administração (http://delibera.hacklab.com.br/wp-admin/edit.php?post_type=pauta) existe um botão "Forçar fim de prazo" que muda o estágio da pauta.

Ainda na página que lista as pautas na interface pública, existe um botão para que, caso a opção esteja habilitado, os usuários criem novas pautas.

Uma pauta quando criada entra primeiro em validação (se esta opção estiver habilitada). Neste estágio os usuários votam para decidir se está pauta deve ou não entrar em discussão. Uma vez atingido o número requisitado de validações ela entra automaticamente em discussão.

Em uma pauta em discussão os usuários podem criar novos comentários que podem ser uma opinião ou então uma proposta de encaminhamento. Após o fim do prazo da discussão ela segue diretamente para votação dos encaminhamentos ou então se a opção de relatoria estiver habilitada, um relator deve revisar os encaminhamentos e escolher quais devem seguir para votação. O relator pode nessa fase criar novos encaminhamentos com base em mais de um proposto pelos usuários.

Por fim, os usuários votam nos encaminhamentos preferidos e ao fim do prazo a pauta é concluída e os encaminhamentos são exibidos ordenados pelo número de votos.