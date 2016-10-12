# work in progress for 2sxc 08.06.00 beta

[//]: # "Just fyi: this is a comment - it won't show up in the resulting output"

[//]: # "Notes on naming your new files"
[//]: # "Because we use a flat structure like wikipedia, which also makes linking between pages more reliable"
[//]: # "To keep things clear though, please use fairly clear names like 'JavaScript-2sxc.Property.md'"

# JavaScript: Edit Commands
[//]: # "The title should say if it's an event/method/property, the name, + the Technology like Razor, JavaScript, jQuery"

## Purpose / Description
[//]: # "short description / purpose, 2-3 lines"
Whenever you press a button in the edit-ui, a edit-command is handled by the javascript layer. These commands  are things like

* `edit` an item on the screen
* open the `layout`-picker dialog for a content-block

To keep things simple, these commands all have the convention of using a **short command name** like `new`, some **parameters** like `entityId` which differ for each command and usually some context like _this is happening in the module 7503_.   

## How to use
[//]: # "usually start with some demo code, as it's probably the quickest way to learn"

In most cases you don't have to even think about this, because the hover-buttons will automatically call the command as needed. But there are cases where you may want to do so yourself - for example with very custom buttons or if you want to automate something. Here's an example:

```javascript
// the function which does this
function openLayout(moduleId){
    var command = {
        action: "layout"
    }
    $2sxc(moduleId).manage.run(command);
}

// the jquery call to do this on-load
$(function() {
    openLayoutOnPageLoad(740);
})
```

might seem far fetched, and it probably is. How about a custom button just because you don't like the floating buttons:

```html
<a onclick="$2sxc(this).manage.run({ action: 'layout' }, event)">
    change layout
</a>
```
This last example gets the $2sxc-controller related to the `<a>` tag (giving it a context so it knows what module-id, etc.) and executes the command. 

## A Command Before It Is Executed
Every action in the UI is a command, and for it to run, it must know a few things, like

```javascript
    var newCommand = {
        action: "new", 
        contentType: "BlogPost"
    }

    var editItemCommand = {
        action: "edit",
        entityId: 760
    }

    var editSlot7Command = {
        action: "edit",
        useModuleList: true,
        sortOrder: 7
    }
```

## All Commands/Actions & parameters

A command is always a call to start an action. To understand more, check out the [source code][actionsjs]. These are the currently available actions and their parameters:

<table border="0" cellpadding="0" cellspacing="0" width="1034" style="border-collapse:
 collapse;table-layout:fixed;width:776pt">
 <colgroup><col width="130" style="mso-width-source:userset;mso-width-alt:4754;width:98pt">
 <col width="84" style="mso-width-source:userset;mso-width-alt:3072;width:63pt">
 <col width="436" style="mso-width-source:userset;mso-width-alt:15945;width:327pt">
 <col width="64" span="6" style="width:48pt">
 </colgroup><tbody><tr height="20" style="height:15.0pt">
  <td height="20" class="xl1513480" width="130" style="height:15.0pt;width:98pt"></td>
  <td class="xl1513480" width="84" style="width:63pt"></td>
  <td class="xl1513480" width="436" style="width:327pt"></td>
  <td class="xl1513480" width="64" style="width:48pt"></td>
  <td class="xl1513480" width="64" style="width:48pt"></td>
  <td class="xl1513480" width="64" style="width:48pt"></td>
  <td class="xl1513480" width="64" style="width:48pt"></td>
  <td class="xl1513480" width="64" style="width:48pt"></td>
  <td class="xl1513480" width="64" style="width:48pt"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl1513480" colspan="9" style="height:15.0pt">Instructions:
  Mark the area to export, publish as HTML. Then open in a browser and copy the
  HTML from the Inspect-Window out to paste into the Markdown page</td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl1513480" style="height:15.0pt"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl1513480" style="height:15.0pt"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl6613480" width="130" style="height:15.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:700;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;border-top:.5pt solid black;
  border-right:none;border-bottom:.5pt solid black;border-left:none">Action
  Name</td>
  <td class="xl6613480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:700;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;border-top:.5pt solid black;border-right:none;
  border-bottom:.5pt solid black;border-left:none">Purpose</td>
  <td class="xl6613480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:700;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;border-top:.5pt solid black;border-right:none;
  border-bottom:.5pt solid black;border-left:none">Description and Parameters</td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="180" style="height:135.0pt">
  <td height="180" class="xl6513480" width="130" style="height:135.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">new</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Edit</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Open
  the edit-dialog for a new content-item. <br>
    * contentType<br>
    <br>
    Then it needs either the ID...:<br>
    * entityId<br>
    <br>
    ...or it needs the position within the list:<br>
    * useModuleList: true <br>
    * sortOrder: [number] (important so it knows the position</td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="80" style="height:60.0pt">
  <td height="80" class="xl6513480" width="130" style="height:60.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">add</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Edit</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Adds a content-item to the current list of items,
  right below the item where it was clicked.<br>
    * useModuleList: true (required to be true for it to work)<br>
    * sortOrder: [number] (important so it knows the position)</td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="160" style="height:120.0pt">
  <td height="160" class="xl6513480" width="130" style="height:120.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">edit</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Edit</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Opens
  the edit-dialog. If the item is module-content it may also open the
  presentation-item as well. <br>
    It needs either the ID...:<br>
    * entityId<br>
    <br>
    ...or it needs the position within the list:<br>
    * useModuleList: true <br>
    * sortOrder: [number] (important so it knows the position</td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl6513480" width="130" style="height:15.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">dash-view / dash</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">todo</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">todo</td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="40" style="height:30.0pt">
  <td height="40" class="xl6513480" width="130" style="height:30.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">app-import</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Manage</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Open
  the app-import dialog to import a new app.<br>
    * [no parameters]</td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl6513480" width="130" style="height:15.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">metadata</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Edit</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">todo</td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6513480" width="130" style="height:45.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">remove</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">List</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Removes
  an item from a list of items. <br>
    * useModuleList: true (required to be true for it to work)<br>
    * sortOrder: [number] (important so it knows the position)</td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl6513480" width="130" style="height:15.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">delete</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">-</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">doesn't exist yet</td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6513480" width="130" style="height:45.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">moveup</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">List</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Move a
  content-item up one position in the list<br>
    * useModuleList: true (required to be true for it to work)<br>
    * sortOrder: [number] (important so it knows the position)</td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6513480" width="130" style="height:45.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">movedown</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">List</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Move a content-item down one position in the
  list<br>
    * useModuleList: true (required to be true for it to work)<br>
    * sortOrder: [number] (important so it knows the position)</td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl6513480" width="130" style="height:15.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">sort</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">List</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Open a
  dialog to manually re-order items in a list.</td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6513480" width="130" style="height:45.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">publish</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Edit</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Tells the system to update a content-items status
  to published. If there was a published and a draft before, the draft will
  replace the previous item.<span style="mso-spacerun:yes">&nbsp;</span></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6513480" width="130" style="height:45.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">replace</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Edit
  Slot</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Only
  available on module-assigned content items. Will open the dialog to assign a
  different content-item in this slot.<br>
    *…</td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6513480" width="130" style="height:45.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">layout</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Design</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Opens the in-page dialog to change the layout of
  the current content.<br>
    * [no parameters needed]</td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl6513480" width="130" style="height:15.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">develop</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Develop</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Opens
  the template-editor dialog in a new window.</td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="40" style="height:30.0pt">
  <td height="40" class="xl6513480" width="130" style="height:30.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">contentitems</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Admin</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Opens the dialog to manage content-items for the
  current template. Will use the settings of the current template to open.<span style="mso-spacerun:yes">&nbsp;</span></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="40" style="height:30.0pt">
  <td height="40" class="xl6513480" width="130" style="height:30.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">contenttype</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Develop</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Opens
  the dialog to view or change the current content-type, meaning you can change
  what fields it has, their types etc.</td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl6513480" width="130" style="height:15.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">app</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Admin</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Opens the app-admin dialog.</td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl6513480" width="130" style="height:15.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">zone</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Admin</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Opens
  the manage all apps dialog.</td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl6513480" width="130" style="height:15.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">custom</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Special</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Execute custom javascript…</td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <tr height="40" style="height:30.0pt">
  <td height="40" class="xl6513480" width="130" style="height:30.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;border-top:none;border-right:
  none;border-bottom:.5pt solid black;border-left:none;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">more</td>
  <td class="xl6513480" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;border-top:none;border-right:none;border-bottom:
  .5pt solid black;border-left:none;background:#D9D9D9;mso-pattern:#D9D9D9 none">Ui</td>
  <td class="xl6513480" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;border-top:none;border-right:none;border-bottom:
  .5pt solid black;border-left:none;background:#D9D9D9;mso-pattern:#D9D9D9 none">Only
  needed in toolbars, creates a "…" button which flips through the
  menu-buttons.<span style="mso-spacerun:yes">&nbsp;</span></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
  <td class="xl1513480"></td>
 </tr>
 <!--[if supportMisalignedColumns]-->
 <tr height="0" style="display:none">
  <td width="130" style="width:98pt"></td>
  <td width="84" style="width:63pt"></td>
  <td width="436" style="width:327pt"></td>
  <td width="64" style="width:48pt"></td>
  <td width="64" style="width:48pt"></td>
  <td width="64" style="width:48pt"></td>
  <td width="64" style="width:48pt"></td>
  <td width="64" style="width:48pt"></td>
  <td width="64" style="width:48pt"></td>
 </tr>
 <!--[endif]-->
</tbody></table>








```html

```

```c#
    // Some Code

```
Short explanation for the code

```javascript
    // maybe more code

```
More explanations 

## How it works
[//]: # "Some explanations on the functionality"
...

## Notes and Clarifications
[//]: # "just add your special cases etc. here"
...

## Read also
[//]: # "Additional links - often within this documentation, but can also go elsewhere"

* [InstancePurpose][InstancePurpose] - which tells you why the current code is running so you could change the data added
* [CustomizeData][CustomizeData]

## Demo App and further links
[//]: # "Apps which provide sample code using this"

You should find some code examples in this demo App
* [FAQ with Categories](http://2sxc.org/en/apps/app/faq-with-categories-and-6-views)

More links: [Description of the feature on 2sxc docs](http://2sxc.org/en/Docs-Manuals/Feature/feature/2683)

## History
[//]: # "If possible, tell when it was added or modified strongly"

1. Introduced in 2sxc ??.??
2. 

[//]: # "This is a comment - for those who have never seen this"
[//]: # "The following lines are a list of links used in this page, referenced from above"
[actionsjs]: https://github.com/2sic/2sxc/blob/master/src/inpage/actions/2sxc._actions.js
[InstancePurpose]:(Razor-SexyContentWebPage.InstancePurpose)
[CustomizeSearch]:(Razor-SexyContentWebPage.CustomizeSearch)