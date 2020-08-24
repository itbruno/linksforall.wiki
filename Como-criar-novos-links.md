### Criando novos links
Abra o arquivo `links.js` que fica na pasta `/js/links.js` em um editor de texto.
Para criar um novo link basta copiar e colar o bloco de código no arquivo da seguinte forma:

```js
const links = [
    // copia daqui
    {
        title: 'Repositório com o código do projeto Linksforall',
        category_id: 'projects',
        link: 'https://tinu.be/linksforall',
        icon: 'projects',
    },
    // até aqui

    // cola aqui
```
Então ficaria assim:
```js
const links = [
    // copia daqui
    {
        title: 'Repositório com o código do projeto Linksforall',
        category_id: 'projects',
        link: 'https://tinu.be/linksforall',
        icon: 'projects',
    },
    // até aqui

    // Cola aqui
    {
        title: 'Repositório com o código do projeto Linksforall',
        category_id: 'projects',
        link: 'https://tinu.be/linksforall',
        icon: 'projects',
    },
```
Agora basta editar o conteúdo entre aspas e você terá o link criado.
Lembrando que o `category_id` tem que ser o mesmo de uma das categorias já criadas.