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
get_template_part("blocks/includes/forms/form_{$form}/form_{$form}"
```
Dessa maneira ganha-se maior flexibilidade em mesclar seções com componentes independentes ou componentes que compartilhem as mesmas informações.


***


## Criando o ACF para o bloco
Ao criar um novo grupo de campos, o nome do ACF deve ser igual ao nome amigável que demos para o bloco, como por exemplo Contato 01. Após criar o grupo iremos escolher o tipo de campo **grupo**, onde o rótulo do campo será o mesmo nome do grupo e o rótulo será o mesmo nome do arquivo PHP, ficando dessa forma:
![Criando acf do bloco](https://github.com/gabrielantunes7711/wiki/blob/main/block-theme/acf-register.jpg)
