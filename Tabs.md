The Tabs control HTML model:
```html
<div class="Tabs" data-tabsname=T1">
    <div class="Button">Tab 1</div>
    <div class="Button">Tab 2</div>
</div>
```

JS:
```js
facefull.Tabs["T1"].onTabChanged = function(tabnum) {
    console.log("Active tab:", tabnum);
}

facefull.Tabs["T1"].doSelectTab(0);
```
