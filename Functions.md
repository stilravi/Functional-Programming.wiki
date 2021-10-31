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

```javascript
fetch("./dataset/dataset.json")
.then(response => response.json())
.then(data => {
  data.forEach(object => {
      let result = changeToString(object['Kaas is ook een zoogdier?']);
      result = removeQuestionMarks(result)
      result = removeDots(result)
      result = removeCapitals(result)
      console.log(result);
  })
});

function changeToString(data) {
  let stringify = String(data);
  return stringify;
}

function removeQuestionMarks(str) {
  return str.replaceAll('?', '');
}

function removeDots(str) {
  return str.replace(/\.+$/, "");
  // https://stackoverflow.com/questions/20925157/remove-dot-sign-from-the-end-of-the-string
}

function removeCapitals(str) {
  return str.toLowerCase();
}
```