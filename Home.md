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
No parâmetro **name** será registrado o id do bloco, importante utilizar como separador o hífen ( - ), não utilizar underline ( _ ) nem camelCase. Como padrão de nomenclatura o **name** será composto pelo nome dado ao grupo do bloco concatenado com um id único de dois dígitos.\
Ex.: contact-01

No parâmetro **title** será registrado o nome do bloco ao qual será disposto para o usuário na seleção de blocos

