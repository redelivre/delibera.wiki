O Delibera é um plugin para [WordPress](http://wordpress.org) para democracia online. Ele permite a discussão e deliberação de encaminhamentos relacionados a uma pauta por uma comunidade de usuários.

### Instalação

* Baixe e descompacte o [arquivo](https://github.com/ethymos/delibera/archive/1.0.zip) da última versão do Delibera.
* Renomeie a pasta _src_ para _delibera_ e mova ela para dentro da pasta _plugins_ da sua instalação do WordPres.
* Na interface de administração do WordPress, na página de plugins, ative o plugin Delibera

### Configuração do plugin

Na interface de administração do Wordpress existem três páginas para configurar o plugin do Delibera. Na página "Configurações do Plugin" (ver screenshot abaixo) você pode definir o comportamento geral do plugin.

- se os usuários assinantes podem criar novas pautas
- quantos dias dura cada um dos estágios de uma pauta
- se uma pauta precisa ser validada antes de entrar em discussão
- se uma pauta precisa ter uma relatoria antes de entrar em votação

Na página "Notificações" (http://delibera.hacklab.com.br/wp-admin/admin.php?page=delibera-notifications) é possível definir quais são as mensagens enviadas por e-mail para os usuários que estão acompanhando as pautas em cada um dos estágios.

### Criação de pautas

E por fim na página "Pautas" (http://delibera.hacklab.com.br/wp-admin/edit.php?post_type=pauta) é possível criar novas pautas ou editar aquelas que já existem. Uma pauta funciona de maneira semelhante a um post. Tendo a mais somente os intervalos de duração de cada um dos estágios e a quantidade de validações necessárias para que seja aprovada e entre em discussão.

Na página que lista as pautas (http://delibera.hacklab.com.br/pauta/) deixamos uma pauta para cada estágio. Mas sugiro que vocês também criem uma pauta e simulem todo o seu ciclo de vida. Para facilitar isso, na página de pautas na interface de administração (http://delibera.hacklab.com.br/wp-admin/edit.php?post_type=pauta) existe um botão "Forçar fim de prazo" que muda o estágio da pauta.

Ainda na página que lista as pautas na interface pública, existe um botão para que, caso a opção esteja habilitado, os usuários criem novas pautas.

Uma pauta quando criada entra primeiro em validação (se esta opção estiver habilitada). Neste estágio os usuários votam para decidir se está pauta deve ou não entrar em discussão. Uma vez atingido o número requisitado de validações ela entra automaticamente em discussão.

Em uma pauta em discussão os usuários podem criar novos comentários que podem ser uma opinião ou então uma proposta de encaminhamento. Após o fim do prazo da discussão ela segue diretamente para votação dos encaminhamentos ou então se a opção de relatoria estiver habilitada, um relator deve revisar os encaminhamentos e escolher quais devem seguir para votação. O relator pode nessa fase criar novos encaminhamentos com base em mais de um proposto pelos usuários.

Por fim, os usuários votam nos encaminhamentos preferidos e ao fim do prazo a pauta é concluída e os encaminhamentos são exibidos ordenados pelo número de votos.