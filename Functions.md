Wordt nog aangevuld ✏️

```javascript
fetch("./dataset/dataset.json")
  .then(response => response.json())
  .then(data => {
    data.forEach(object => {
        let result = removeQuestionMarks(object['Kaas is ook een zoogdier?']);
        console.log(result);
    })
  });

function removeQuestionMarks(data) {
  let stringify = String(data);
  return stringify.replaceAll('.', '').replaceAll('?', '').toLowerCase();;
}
```