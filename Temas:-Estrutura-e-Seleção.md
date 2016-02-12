O projeto Delibera previu desde o início a criação de diversos temas visuais para o plugin, com a continuidade do desenvolvimento novos hooks, templates específicos e temas estão sendo criados. 

### Estrutura

A estrutura básica do tema é formada por 3 templates:

* archive-pauta.php (lista de pauta)
* single-pauta.php (uma pauta simples)
* delibera_style.css (estilos)

Caso algum desses arquivos não existam no tema, serão carregados os templates contidos no tema padrão do plugin "Atenas":
* archive-pauta.php
* loop-pauta.php
* delibera-loop-archive.php
* single-pauta.php
* delibera_style.css

Aqui está o local onde isso é definido caso queiram mudar o tema padrão https://github.com/ethymos/delibera/blob/master/delibera_themes.php#L66

O template _delibera-loop-archive.php_ permite mudanças no loop da _archive-pauta.php_.

### Exemplo de template para listar pautas

Esse arquivo estava dentro do repositório mas como não era utilizado pelo plugin, trouxe ele para cá, o nome no repositório era [delibera_loop_pauta.php](https://github.com/lpirola/delibera/blob/7c0641bcacae810a571d567ffe58c429a0bb61e7/delibera_loop_pauta.php)

```php
<div id="post-<?php the_ID(); ?>" <?php post_class(); ?>>
			<h2 class="entry-title"><a href="<?php the_permalink(); ?>" title="<?php printf( esc_attr__( 'Permalink to %s', 'twentyten' ), the_title_attribute( 'echo=0' ) ); ?>" rel="bookmark"><?php the_title(); ?></a></h2>

			<div class="entry-meta">
				
				<span class="entry-author author vcard">
					<?php _e( 'Discussão criada por', 'delibera' ); ?>
					<a class="url fn n" href="<?php echo get_author_posts_url( get_the_author_meta( 'ID' ) ); ?>" title="<?php printf( __( 'Ver o perfil de %s', 'delibera' ), get_the_author() ); ?>">
						<?php the_author(); ?>
					</a>
				</span><!-- entry-date -->
				
				<span class="entry-date">
					<?php echo ' ' . __( 'em', 'delibera' ) . ' '; ?>
					<?php the_date('m/d/y'); ?>
				</span><!-- .entry-date -->
			
				<span class="entry-prazo">
					<?php
						if ( delibera_get_prazo( $post->ID ) == -1 )
							_e( 'Prazo encerrado', 'delibera' );
						else
							printf( _n( 'Encerra em um dia', 'Encerra em %1$s dias', delibera_get_prazo( $post->ID ), 'delibera' ), number_format_i18n( delibera_get_prazo( $post->ID ) ) );
					?>
				</span><!-- .entry-prazo -->
				
			</div><!-- .entry-meta -->

	<?php if ( is_archive() || is_search() ) : // Only display excerpts for archives and search. ?>
			<div class="entry-content">
				<?php the_excerpt(); ?>
			</div><!-- .entry-summary -->
	<?php else : ?>
			<div class="entry-content">
				<?php //the_content( __( 'Continue lendo', 'delibera'), true );
					$content = $post->post_content;
					$content = apply_filters('the_content', $content);
					$content = str_replace(']]>', ']]>', $content);
					echo $content;
				?>
				<?php wp_link_pages( array( 'before' => '<div class="page-link">' . __( 'Páginas:', 'delibera' ), 'after' => '</div>' ) ); ?>
			</div><!-- .entry-content -->
	<?php endif; ?>

			<div class="entry-utility">
				<?php if ( count( get_the_category() ) ) : ?>
					<span class="cat-links">
						<?php printf( __( 'Arquivado em', 'delibera' ), 'entry-utility-prep entry-utility-prep-cat-links', get_the_category_list( ', ' ) ); ?>
					</span>
					<span class="meta-sep">|</span>
				<?php endif; ?>
				<span class="comments-link">
					<a href="<?php echo delibera_get_comments_link(); ?>">
					<?php
					_e( 'Discuta', 'delibera' );
					comments_number( '', ' ('. __( 'Um comentário', 'delibera' ) . ')', ' ('. __( '% comentários', 'delibera' ) . ')' );
					?>
					</a>
				</span>
				<span class="archive-situacao">
					<?php echo delibera_get_situacao($post->ID)->name; ?>
				</span>
			</div><!-- .entry-utility -->
		</div><!-- #post-## -->
```

### Seleção

O sistema permite a seleção do tema que deseja usar no plugin pelo painel de Configurações:

![config-delibera](https://cloud.githubusercontent.com/assets/3632627/12385587/ea770cb6-bda4-11e5-9767-8daf6d42a580.png)
