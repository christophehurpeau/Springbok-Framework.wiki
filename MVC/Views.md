### Presentation

### Templating

#### Echo

h() and h2() are functions equivalents to htmlspecialchars((string)$data,ENT_QUOTES,'UTF-8',true)

- ``<?= $var ?> = {$var} => <?php echo h($var) ?> ``
- ``<?= 'Text' ?> = {$var} => <?php echo h2('Text') ?> ``
- ``<? $var ?> = {=$var} => <?php echo $var ?> ``
- ``<? 'Text' ?> => <?php echo 'Text' ?> ``
- ``{?e $var1 : $var2} => <?php echo (empty($var1) ? $var2 : $var1) ?> ``
- ``{=?e $var1 : $var2} => <?php echo (empty($var1) ? h($var2) : h($var1)) ?> ``
- ``{? $cond => $var1 : $var2} => <?php echo ($cond ? $var1 : $var2) ?>``
- ``{=? $cond => $var1 : $var2} => <?php echo ($cond ? h($var1) : h($var2)) ?> ``


#### Instructions

- ``{if true} => <?php if(true): ?>``
- ``{else} => <?php else: ?>``
- ``{elseif true} => <?php elseif(true): ?>``
- ``{/if} => <?php endif ?>``
- ``{ife $var} => <?php if(empty($var)): ?>``
- ``{if!e $var} => <?php if(!empty($var)): ?>``
- ``{ifnull $var} => <?php if($var===null): ?>``
- ``{if!null $var} => <?php if($var!==null): ?>``
- ``{f $array as $k=>$v} => <?php foreach($array as $k=>$v): ?>``
- ``{/f} => <?php endforeach ?>``
- ``{while true} => <?php while(true): ?>``
- ``{/while} => <?php endwhile ?>``
- ``{* => <?php /*``
- ``*} => */ ?>``
- ``{recursiveFunction $param} => <?php UPhp::recursive(function($1)){ ?>``
- ``{/recursiveFunction} => <?php },$1) ?>``


#### Helpers

- ``{icon 'add'} => <span class="icon add"></span>``
- ``{t 'text'} => <?php echo h2(_t('text')) ?>``
- ``{tC 'text'} => <?php echo h2(_tC('text')) ?>``
- ``{link 'http://springbok-framework.com/'} => <?php echo HHtml::link('http://springbok-framework.com/') ?>``
- ``{link 'Springbok Framework','http://springbok-framework.com/'} => <?php echo HHtml::link('Springbok Framework','http://springbok-framework.com/') ?>``
- ``{iconLink 'add','Add a new thing','/thing/add'} => <?php echo HHtml::iconLink('add','Add a new thing','/thing/add') ?>``
- ``{iconBlockLink 'add','Add a new thing','/thing/add'} => <?php echo HHtml::iconBlockLink('add','Add a new thing','/thing/add') ?>``
- ``{price 15} => <?php echo HFormat::price(15) ?>``
