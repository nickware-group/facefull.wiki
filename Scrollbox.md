The Scrollbox container HTML model:
```html
<div class="Box Scrolling" data-scrollboxname="SB1">
    <div class="Scrolldata">
        Body
    </div>
</div>
```

JS:
```js
// Update scrollbar when you changing the Scrollbox body
facefull.Scrollboxes["SB1"].doUpdateScrollbar();

// Scrolling control
facefull.Scrollboxes["SB1"].doScrollToEnd();

facefull.Scrollboxes["SB1"].setScrollPosition(pos);
```
