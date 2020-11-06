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
`.text((d) => d)` the parameter `d` refers to a single entry in the dataset that a selection is bound to. 

`.text((d) => d + ' USD');` --> output is de dataset met USD achter elk item

`style("color", "blue")` method takes a comma-seperated key-value pair as argument, this way you add inline CSS styles on een dynamic element. 

_D3 is about visualization and presentation of data_

You can use a callback function in the `style()` method and include the conditional logic. `d` as parameter to represent the data point

```
<body>
  <script>
    const dataset = [12, 31, 22, 17, 25, 18, 29, 14, 9];

    d3.select("body").selectAll("h2")
      .data(dataset)
      .enter()
      .append("h2")
      .text((d) => (d + " USD"))
   // Add your code below this line
      
     .style("color", (d) => {
      if( d<20 ) {
      return "red"
      } else {
      return "green"
      }}) 

    // Add your code above this line
  </script>
</body>

```
`attr()` works the same way that `style()` does

Combine display data from an array and add CSS
1. Create a `div` for each data point in the array
2. Give each `div` a dynamic height, using a callback function in the `style()` method that sets height equal to the data value

recall the format to set a style using a callback function:
`.style("cssProperty", (d) => d)`

Opdracht: Add the style() method to the code in the editor to set the height property for each element. Use a callback function to return the value of the data point with the string "px" added to it.

```
<style>
  .bar {
    width: 25px;
    height: 100px;
    display: inline-block;
    background-color: blue;
  }
</style>
<body>
  <script>
    const dataset = [12, 31, 22, 17, 25, 18, 29, 14, 9];

    d3.select("body").selectAll("div")
      .data(dataset)
      .enter()
      .append("div")
      .attr("class", "bar")
      // Add your code below this line

  .style("height", (d) => d + "px")

      // Add your code above this line
  </script>
</body>

```

***

Scalable Vector Graphics

When you place a shape into the `svg` area, you can specify where it goes with `x` and `y` coordinates. The origin point of (0, 0) is in the upper-left corner.  Positive values for x push the shape to the right, and positive values for y push the shape down from the origin point.

The attr() method in D3 accepts a callback function to dynamically set that attribute. The callback function takes two arguments, one for the data point itself (usually d) and one for the index of the data point in the array. The second argument for the index is optional. Here's the format:
```
selection.attr("property", (d, i) => {
  /* 
  * d is the data point value
  * i is the index of the data point in the array
  */
})

```




