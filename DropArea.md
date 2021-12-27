Use the DropArea element to drag and drop files and process them. 

HTML model:
```html
<div class="Box DropArea" data-dropname="DA1">
    Box body
</div>
```

JS:
```js
facefull.DropAreas["DA1"].onFilesCaptured = function(files) {
    // files is a JS FileList
    console.log("Files dropped and captured", files);
}
```
