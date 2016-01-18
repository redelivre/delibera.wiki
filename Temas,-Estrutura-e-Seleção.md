O projeto Delibera previu desde o início a criação de diversos temas visuais para o plugin, com a continuidade do desenvolvimento novos hooks, templates específicos e temas estão sendo criados. 

### Estrutura

A estrutura básica do tema é formado por 3 templates:

* archive-pauta.php (lista de pauta)
* single-pauta.php (uma pauta simples)
* delibera_style.css (estilos)

Caso algum desses arquivos não existam no tema, serão carregados os templates padrão contidos no tema padrão do plugin "Atenas":
* archive-pauta.php
* loop-pauta.php
* delibera-loop-archive.php
* single-pauta.php
* delibera_style.css

Aqui está o local onde isso é definido caso queiram mudar o tema padrão https://github.com/ethymos/delibera/blob/master/delibera_themes.php#L66

O template _delibera-loop-archive.php_ permite mudanças no loop da _archive-pauta.php_.

### Seleção

O sistema permite a seleção do tema que deseja usar no plugin pelo painel de Configurações:

![config-delibera](https://cloud.githubusercontent.com/assets/3632627/12385587/ea770cb6-bda4-11e5-9767-8daf6d42a580.png)

