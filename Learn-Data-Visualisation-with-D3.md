## Intro D3
`select()` method selects one element from the document

`append()` method takes an argument for the element you want to add to the document

`text()` method either sets the text of the selected node, or gets the current text

Opdracht 1:
```
<body>
  <script>
    // Add your code below this line

d3.select('body')
  .append('h1')
  .text('Learning D3')

    // Add your code above this line
  </script>
</body>

```

`selectAll()` method to select a group of elements
`data()` method is used on a selection of DOM elements to attach the data to those elements. The data set is passed as an argument to the method
`enter()` create a new element in the document for each pieces of data in the set

Opdracht:
This code is telling D3 to:
1. select the body
2. select all h2 elementen
3. have d3 create & append an h2 tag voor alles in de dataset
3. de text zegt 'New Title'

```
<body>
  <script>
    const dataset = [12, 31, 22, 17, 25, 18, 29, 14, 9];

    // Add your code below this line
d3.select('body').selectAll('h2')
  .data(dataset)
  .enter()
  .append('h2')
  .text('New Title')
    // Add your code above this line
  </script>
</body>

```




