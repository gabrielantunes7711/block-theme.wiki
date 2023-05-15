# Template de blocos para o editor Gutenberg

## Estrutura dos blocos

blocks\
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


