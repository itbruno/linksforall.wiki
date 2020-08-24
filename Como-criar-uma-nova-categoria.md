### Alterando e criando categorias
Abra o arquivo `links.js` que fica na pasta `/js/links.js` em um editor de texto.

#### Criando uma nova categoria
Para criar uma nova categoria basta copiar e colar
```js
const categories = [
    // Copia daqui 
    {
        title: 'Artigos',
        icon: 'editor',
        category_id: 'articles'
    },
    // até aqui

    // Cola aqui
```
Então ficaria assim
```js
const categories = [
    // Copia daqui 
    {
        title: 'Artigos',
        icon: 'editor',
        category_id: 'articles'
    },
    // até aqui

    // Cola aqui
    {
        title: 'Artigos',
        icon: 'editor',
        category_id: 'articles'
    },
```

o `category_id` **deve** ser diferente para cada categoria pois os links identificarão as categorias por ele.