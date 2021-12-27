The ItemPicker control HTML model:
```html
<div class="ItemPicker Rounded" data-itempickername="IP1">
    <div></div>
    <div></div>
    <div></div>
    <div></div>
</div>
```

JS:
```js
    facefull.ItemPickers["IP1"].onSelect = function(id) {
        console.log("Selected item", id);
    }
    
    facefull.ItemPickers["IP1"].doSelect(0);
```
