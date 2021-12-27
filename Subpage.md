Use the Subpage element to create and control nested pages.

HTML model:
```html
<div class="Box Subpage" data-subpagename="S1">
    <div class="Title">
        <div class="BackButton"></div>
        <div class="TitleText">Subpage title</div>
    </div>
    <div class="Box PageBody">
        Subpage body
    </div>
</div>
```

JS:
```js
if (!facefull.Subpages["S1"].isOpened()) {
    facefull.Subpages["S1"].doSubpageOpen();
}
// ...
facefull.Subpages["S1"].doSubpageClose();
```
