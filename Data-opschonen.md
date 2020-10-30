Notities bij demo-strings

Check met .indexOf of er een bepaald element in een array aanwezig is
```
function quickCheck(arr, elem) {
if(arr.indexOf(elem) >= 0) {
  return true
}
  else return false 
}

console.log(quickCheck(['squash', 'onions', 'shallots'], 'mushrooms'));
```

Using a for loop, this function iterates through and accesses each element of the array, and subjects it to a simple test that we have created. In this way, we have easily and programmatically determined which data items are greater than 10, and returned a new array containing those items.
```
function filteredArray(arr, elem) {
  let newArr = [];
  // Only change code below this line
for (let i = 0; i < arr.length; i++) {
  if (arr[i].indexOf(elem) == -1){
    newArr.push(arr[i]);
  }
}
  // Only change code above this line
  return newArr;
}

console.log(filteredArray([[3, 2, 3], [1, 6, 3], [3, 13, 26], [19, 3, 9]], 3));

```