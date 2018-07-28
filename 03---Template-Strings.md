# Template Strings
These give you the opportunity to mix in variables into your strings.

## Example
```javascript
const name = "Tobias";
console.log(`Hallo ${name}! Willkommen!`);
// Output: "Hall Tobias! Willkommen!
```

## Nested Template Strings
```javascript
// Need an array of objects
const dogs = [
    { name: 'Snickers', age: 2 },
    { name: 'Hugo', age: 8 },
    { name: 'Sunny', age: 1 }
];

// Print out all the dogs
const markup = `
    <ul class="dogs">
      ${dogs.map(dog => `
        <li>
          ${dog.name}
          is
          ${dog.age * 7}
        </li>`).join('')}
    </ul>
`;
document.body.innerHTML = markup;
```