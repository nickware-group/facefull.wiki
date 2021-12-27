The HotkeyHolder control HTML model:
```html
<div class="HotkeyHolder Rounded" data-hotkeyholdername="H1"></div>
```

JS:
```js
facefull.HotkeyHolders["H1"].onHotkey = function(hotkey) {
    AlertShow("Alert", "Hotkey pressed!");
}

facefull.HotkeyHolders["H1"].onHotkeySet = function(hotkey) {
    console.log("Setted hotkey info", hotkey);
}

// Set hotkey with key char and shift, ctrl and alt key modifiers
facefull.HotkeyHolders["H1"].setHotkey(keychar, shiftmod, ctrlmod, altmod);
```
