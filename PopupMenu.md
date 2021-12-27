The PopupMenu element HTML model:
```html
<div class="Button PopupMenuTarget" data-popupmenu="PM1" data-popupmenu-pos="bottom-left">Button with popup menu aligned to left</div>
<div class="Button PopupMenuTarget" data-popupmenu="PM1" data-popupmenu-pos="bottom-right">Button with popup menu aligned to right</div>
<div id="PM1" class="PopupMenu">
    <ul>
        <li>Item 1</li>
        <li>Item 2</li>
        <li>Item 2</li>
        <li class="Separator"></li>
        <li class="Caution">Caution action item (like delete)</li>
    </ul>
</div>
```
Use PopupMenuTarget class to attach popup menu to the element.
