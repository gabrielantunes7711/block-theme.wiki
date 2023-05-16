## Estrutura dos blocos

blocks\
├── includes\
├── block_type\
│   ├── block.json\
│   ├── block_type_id.php\
│   ├── script.js\
│   └── style.scss\

## Modelo do arquivo block.json

```
{
  "name": "",
  "title": "",
  "description": "",
  "style": [],
  "category": "",
  "icon": "",
  "keywords": [],
  "acf": {
    "mode": "preview",
    "renderTemplate": ""
  },
  "align": "full"
}
```
### Descrição das chaves

* **name**: Será registrado o id do bloco, importante utilizar como separador o hífen ( - ), não utilizar underline ( _ ) nem camelCase. Como padrão de nomenclatura o **name** será composto pelo nome dado ao grupo do bloco concatenado com um id único de dois dígitos.\
Ex.: contact-01

* **title**: Será registrado o nome do bloco ao qual será disposto para o usuário na seleção de blocos (utilizar um nome amigável).

* **description**: Descrição do bloco podendo conter alguma explicação sobre o bloco e que tipo de informações ele comporta.

* **style**: Estilo em linha para ser aplicado ao bloco, não recomendável utilizar este parâmetro, caso necessite de algum css adicional no bloco utilizar o campo de **classe adicional** padrão do bloco.

* **category**: Categoria em que o bloco será exibido no editor Gutenberg. As categorias mais comuns do Gutenberg são: 
  - formatting (Formatação)
  - embed (Incorporações)
  - layout (Layout)
  - widgets (Widgets)
  - theme (Estilos de tema)
  - design-elements (Elementos de design)
  - media-text (Mídia e texto)
  - reusable (Blocos reutilizáveis)

Caso precise criar uma categoria específica **nesta seção** é demonstrado o passo a passo.\
A categoria **reusable** não deve ser indicada no parâmetro **category**, está é uma categoria ao qual será gerada no próprio editor Gutenberg quando se há a necessidade de um mesmo bloco conter as mesmas informações em diferentes locais do site, como criar um bloco reutilizável pode ser lido **aqui**.

* **icon**: Nesta chave podemos exibir o ícone que será relacionado ao bloco, [aqui](https://developer.wordpress.org/resource/dashicons) segue a relação de ícones disponíveis.

* **keywords**: Palavras-chave para facilitar na busca pelo bloco.

* **renderTemplate**: Nome do arquivo ao qual será renderizado tanto no front quanto no editor. ex.: content_01.php.

## Modelo do arquivo PHP
O arquivo php será construído conforme necessidade, porém alguns itens são importantes que estejam presentes em todos os blocos. Um deles é uma linha de código para nos fornecer um campo para adicionarmos uma classe adicional.\
Este código será colocado dentro da classe da seção:
```
<?php echo ( !empty( $block_id['class'] ) ? $block_id['class'] : '' ); ?>
```
Substituindo **$block_id** pelo nome que demos ao bloco no ACF teremos mais praticidade em editar o css de um bloco específico.

Quando se há a necessidade de chamar algum componente que é independente do bloco, como um card de post ou um formulário por exemplo será criado um campo numérico para o preenchimento do id do componente, ficando dessa forma:
```
$form_id = $contact_01['form']['id']
get_template_part("blocks/includes/forms/form_{$form_id}/form_{$form_id}"
```
Caso haja necessidade de passar valores para o componente deverá ser feito desta forma:

```
$form_id = $contact_01['form']['id']
get_template_part("blocks/includes/forms/form_{$form_id}/form_{$form_id}", null, $args = [
  'title' => $contact_01['form']['title'],
  'subtitle' => $contact_01['form']['subtitle']
]); 
```
Dessa maneira ganha-se maior flexibilidade em mesclar seções com componentes independentes ou componentes que compartilhem as mesmas informações.


***


## Criando o ACF para o bloco

### Criando o grupo de campos
Ao criar um novo grupo de campos, o nome do ACF deve ser igual ao nome amigável que demos para o bloco, como por exemplo Contato 01. Após criar o grupo iremos escolher o tipo de campo **grupo**, onde o rótulo do campo será o mesmo nome do grupo e o nome do campo será o mesmo nome do arquivo PHP, ficando dessa forma:


![Criando acf do bloco](https://github.com/gabrielantunes7711/wiki/blob/main/block-theme/acf-register.jpg)
\

Após esta etapa cria-se os campos conforme necessidade, lembrando apenas de criar dentro do grupo principal do bloco um campo de texto com o rótulo **Classe Adicional** e o nome **class**. Este campo servirá para colocarmos uma classe adicional no bloco caso haja necessidade.

### Registrando o ACF
Com todos os campos necessários criados é hora de relacioná-lo ao bloco desejado. Em **location rules** em **configurações** do ACF iremos escolher a opção **bloco** em **Mostrar este grupo de campos se**, após selecionando a opção **igual a** e por fim escolhendo o bloco ao qual deseja-se relacionar estes campos, ficando desta forma:


![Registro do bloco](https://github.com/gabrielantunes7711/wiki/blob/main/block-theme/acf-block-register.jpg)


## Diretório blocks/includes
Está pasta irá comportar todo e qualquer componente que receberá suas informações ou do bloco em que está inserido ou de forma automática a partir de uma lógica própria. Como exemplo de um componente que recebe as informações da própria seção podemos citar um formulário e um componente que possui sua própria lógica podemos citar um card que exibe informações de posts.

### Estrutura da pasta
includes\
├── component_category\
│   ├── component_category_id\
│   │   ├── component_category_id.php\
│   │   └── style.scss\


### Criando um componente dependente
Para que um componente dependente funcione em diferentes blocos é necessário que nesses blocos tenhamos dado suporte para os mesmos tipos de informações, em exemplo neste bloco podemos ter os campos de título, subtítulo e texto do botão.

![formulário](https://github.com/gabrielantunes7711/wiki/blob/main/block-theme/form.jpg)

Dessa forma em blocos que utilizem formulários é gerado estes respetivos campos para serem passados para o componente através dos args da função get_template_part() como exposto [aqui](https://github.com/gabrielantunes7711/block-theme/wiki/Template-de-blocos-para-o-editor-Gutenberg#modelo-do-arquivo-php).
Confira na [página de componentes](https://github.com/gabrielantunes7711/block-theme/wiki/Estrutura-de-Componentes) as variáveis necessárias em cada um.