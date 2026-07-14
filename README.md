# editorjs-maxlength
a snippet to add the feature maxlenght to your editorjs


```js

const holder = document.getElementById("selector");

holder.addEventListener('beforeinput', e => {
  if (e.inputType.startsWith('delete')) {
    return;
  }

  const length = holder.innerText.length;

  if (length >= MAX_LENGTH) {
    e.preventDefault();
  }
});

```

