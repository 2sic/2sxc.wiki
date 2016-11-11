[//]: # "Just fyi: this is a comment - it won't show up in the resulting output"

[//]: # "Notes on naming your new files"
[//]: # "Because we use a flat structure like wikipedia, which also makes linking between pages more reliable"
[//]: # "To keep things clear though, please use fairly clear names like 'JavaScript-2sxc.Property.md'"

# Html & JS: quickE - Quick Edit 2.0

## Purpose / Description
quickE (pronounced quicky) is the quick-edit feature inside 2sxc to quickly add / move modules and inner content blocks. It supports touch and usually is used with a mouseover. 

Version 2.0 added configurability and more. 

## How to use
By default any page that has _any_ 2sxc module added will automatically load quickE because it needs it to provide buttons/toolbars for inner content blocks. 

We also recommend to include the JS in the skin by default, so that quickE is already enabled on empty pages as well. Here's how:

```ascx
<%@ Register tagprefix="Edit" tagname="QuickEdit" src="~/DesktopModules/ToSIC_SexyContent/DnnWebForms/Skins/QuickEdit.ascx" %>
<Edit:QuickEdit runat="server" />
```
The above lines first tell .net that this control QuickEdit exists, and then adds it to the page using the `<Edit:...>` tag. Note that this tag won't create any HTML, it will just tell DNN that it must load the relevant JavaScripts when a user is logged on. 
Once it's included, it will just work automatically. 

### Minor warning
Right now (2016-11-11) there is still a styling issue with dnn-panes which are still empty. It's a bit tricky to add modules to them, we're still working on it. 

### Auto-Disabled Module-Quick-Edit on Details Pages
By default quickE will change it's behavior if it finds inner-content blocks. The reason is that often inner-blocks are found on **child** pages of something, for example in blog-post details. If the user could insert both modules and inner-content on a details page, then the user would often _by accident_ insert modules (instead of content-blocks). The user would believe that he did the right thing, when in reality the newly added module would now show up on all other details-pages as well. 

Now there are cases where this auto-disable shouldn't happen - for example in accordeon-style modules which are used on normal pages. This can be configured as explained below:

## Configuring quickE Quick-Edit
Since quickE 2.0 (released in 2sxc 8.6.1) you can now also configure it a bit. Here are the most important features

1. enable / disable the entire quickE
1. enable / disable module quick-edit
1. enable / disable inner-block quick edit

To do this, just add a `quick-edit-config="{...}"` attribute to any DOM node with the desired configuration. Here's what will happen

1. if you add it to a skin-dom-node, you can set "defaults" like "never enable at all"
1. if you add it to a view-template, you can change the behavior if that view is included

### Why include it in a View?
As explained above, quickE changes it's behavior by default if it finds inner-content. This is desired on details-views, but not on templates which just create more complex content on a normal page. So on these templates, you could add a config to continue enabling module-quick-edit.

### The Configuration Object Structure
```JavaScript
config = {
  enabled: true, // default
  modules: {
   enabled: null // auto-detect, can also be true/false
  },
  innerBlocks: {
   enabled: null // auto-detect, can also be true/false
  }
}
```

## Read also
* [Inner Content Blocks](http://2sxc.org/en/blog/post/designing-articles-with-inner-content-blocks-new-in-8-4-like-modules-inside-modules) - blog about inner content-blocks

## Demo App and further links
You should find some code examples in this demo App
* [2sxc blog](http://2sxc.org/en/apps/app/dnn-blog-app-for-dnn-dotnetnuke)

## History
1. Introduced in 2sxc v08.04
2. Enhanced / made configurable in 2sxc 08.06.01

[//]: # "The following lines are a list of links used in this page, referenced from above"
[somethingnotused]:innerlink