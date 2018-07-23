# Convertations
```javascript
// Convert a Nodelist to an array (imagine like selecting a <li>-list)
const list = Array.from(document.querySelectorAll('.list'));

// Convert each element in array to float
const newArray = myArray.map(item => parseFloat(item)); 
```