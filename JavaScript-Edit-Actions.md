# work in progress for 2sxc 08.06.00 beta

[//]: # "Just fyi: this is a comment - it won't show up in the resulting output"

[//]: # "Notes on naming your new files"
[//]: # "Because we use a flat structure like wikipedia, which also makes linking between pages more reliable"
[//]: # "To keep things clear though, please use fairly clear names like 'JavaScript-2sxc.Property.md'"

# JavaScript: CMS UI Actions / Edit Actions
[//]: # "The title should say if it's an event/method/property, the name, + the Technology like Razor, JavaScript, jQuery"

## Purpose / Description
[//]: # "short description / purpose, 2-3 lines"
Whenever you press a button in the edit-ui, a edit-command is handled by the javascript layer. These commands always call an **Action**

Note that you don't usually need to know this. These are fairly advanced use cases. 

## How to use
[//]: # "usually start with some demo code, as it's probably the quickest way to learn"

In most cases you don't have to even think about this, because the hover-buttons will automatically build the [command](JavaScript-Edit-Command) as needed and thereby execute an **action**. But there are cases where you may want to do so yourself - for example with very custom buttons or if you want to automate something. 

To see how you could use them, you should
* read about [commands](JavaScript-Edit-Command)
* read about Toolbars todo


## All Actions & Parameters

A command is always a call to start an action. To understand more, check out the [source code][actionsjs]. These are the currently available actions and their parameters:

<table border="0" cellpadding="0" cellspacing="0" width="650" style="border-collapse:
 collapse;table-layout:fixed;width:488pt">
 <colgroup><col width="130" style="mso-width-source:userset;mso-width-alt:4754;width:98pt">
 <col width="84" style="mso-width-source:userset;mso-width-alt:3072;width:63pt">
 <col width="436" style="mso-width-source:userset;mso-width-alt:15945;width:327pt">
 </colgroup><tbody><tr height="20" style="height:15.0pt">
  <td height="20" class="xl6422490" width="130" style="height:15.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:700;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;border-top:.5pt solid black;
  border-right:none;border-bottom:.5pt solid black;border-left:none">Action
  Name</td>
  <td class="xl6422490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:700;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;border-top:.5pt solid black;border-right:none;
  border-bottom:.5pt solid black;border-left:none">Purpose</td>
  <td class="xl6422490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:700;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;border-top:.5pt solid black;border-right:none;
  border-bottom:.5pt solid black;border-left:none">Description and Parameters</td>
 </tr>
 <tr height="180" style="height:135.0pt">
  <td height="180" class="xl6322490" width="130" style="height:135.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">new</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Edit</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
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
 </tr>
 <tr height="80" style="height:60.0pt">
  <td height="80" class="xl6322490" width="130" style="height:60.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">add</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Edit</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Adds a content-item to the current list of items,
  right below the item where it was clicked.<br>
    * useModuleList: true (required to be true for it to work)<br>
    * sortOrder: [number] (important so it knows the position)</td>
 </tr>
 <tr height="160" style="height:120.0pt">
  <td height="160" class="xl6322490" width="130" style="height:120.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">edit</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Edit</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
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
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl6322490" width="130" style="height:15.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">dash-view / dash</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">todo</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">todo</td>
 </tr>
 <tr height="40" style="height:30.0pt">
  <td height="40" class="xl6322490" width="130" style="height:30.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">app-import</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Manage</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Open
  the app-import dialog to import a new app.<br>
    * [no parameters]</td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl6322490" width="130" style="height:15.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">metadata</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Edit</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">todo</td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6322490" width="130" style="height:45.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">remove</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">List</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Removes
  an item from a list of items. <br>
    * useModuleList: true (required to be true for it to work)<br>
    * sortOrder: [number] (important so it knows the position)</td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl6322490" width="130" style="height:15.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">delete</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">-</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">doesn't exist yet</td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6322490" width="130" style="height:45.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">moveup</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">List</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Move a
  content-item up one position in the list<br>
    * useModuleList: true (required to be true for it to work)<br>
    * sortOrder: [number] (important so it knows the position)</td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6322490" width="130" style="height:45.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">movedown</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">List</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Move a content-item down one position in the
  list<br>
    * useModuleList: true (required to be true for it to work)<br>
    * sortOrder: [number] (important so it knows the position)</td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl6322490" width="130" style="height:15.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">sort</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">List</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Open a
  dialog to manually re-order items in a list.</td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6322490" width="130" style="height:45.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">publish</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Edit</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Tells the system to update a content-items status
  to published. If there was a published and a draft before, the draft will
  replace the previous item.<span style="mso-spacerun:yes">&nbsp;</span></td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6322490" width="130" style="height:45.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">replace</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Edit
  Slot</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Only
  available on module-assigned content items. Will open the dialog to assign a
  different content-item in this slot.<br>
    *…</td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6322490" width="130" style="height:45.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">layout</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Design</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Opens the in-page dialog to change the layout of
  the current content.<br>
    * [no parameters needed]</td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl6322490" width="130" style="height:15.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">develop</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Develop</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Opens
  the template-editor dialog in a new window.</td>
 </tr>
 <tr height="40" style="height:30.0pt">
  <td height="40" class="xl6322490" width="130" style="height:30.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">contentitems</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Admin</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Opens the dialog to manage content-items for the
  current template. Will use the settings of the current template to open.<span style="mso-spacerun:yes">&nbsp;</span></td>
 </tr>
 <tr height="40" style="height:30.0pt">
  <td height="40" class="xl6322490" width="130" style="height:30.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">contenttype</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Develop</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Opens
  the dialog to view or change the current content-type, meaning you can change
  what fields it has, their types etc.</td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl6322490" width="130" style="height:15.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">app</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Admin</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Opens the app-admin dialog.</td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl6322490" width="130" style="height:15.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">zone</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Admin</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">Opens
  the manage all apps dialog.</td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl6322490" width="130" style="height:15.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri">custom</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Special</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">Execute custom javascript…</td>
 </tr>
 <tr height="40" style="height:30.0pt">
  <td height="40" class="xl6322490" width="130" style="height:30.0pt;width:98pt;
  font-size:11.0pt;color:black;font-weight:400;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;border-top:none;border-right:
  none;border-bottom:.5pt solid black;border-left:none;background:#D9D9D9;
  mso-pattern:#D9D9D9 none">more</td>
  <td class="xl6322490" width="84" style="width:63pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;border-top:none;border-right:none;border-bottom:
  .5pt solid black;border-left:none;background:#D9D9D9;mso-pattern:#D9D9D9 none">Ui</td>
  <td class="xl6322490" width="436" style="width:327pt;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;border-top:none;border-right:none;border-bottom:
  .5pt solid black;border-left:none;background:#D9D9D9;mso-pattern:#D9D9D9 none">Only
  needed in toolbars, creates a "…" button which flips through the
  menu-buttons.<span style="mso-spacerun:yes">&nbsp;</span></td>
 </tr>
 <!--[if supportMisalignedColumns]-->
 <tr height="0" style="display:none">
  <td width="130" style="width:98pt"></td>
  <td width="84" style="width:63pt"></td>
  <td width="436" style="width:327pt"></td>
 </tr>
 <!--[endif]-->
</tbody></table>




## How it works
[//]: # "Some explanations on the functionality"
...

## Notes and Clarifications
[//]: # "just add your special cases etc. here"
...

## Read also
[//]: # "Additional links - often within this documentation, but can also go elsewhere"

* [JavaScript Edit Commands](JavaScript-Edit-Commands)
* [JavaScript Toolbar]

## Demo App and further links
[//]: # "Apps which provide sample code using this"

...

## History
[//]: # "If possible, tell when it was added or modified strongly"

1. Introduced in 2sxc 06.00
2. Majorly improved in 2sxc 08.00
3. Provided for custom use in 2sxc 08.06

[//]: # "This is a comment - for those who have never seen this"
[//]: # "The following lines are a list of links used in this page, referenced from above"
[actionsjs]: https://github.com/2sic/2sxc/blob/master/src/inpage/actions/2sxc._actions.js