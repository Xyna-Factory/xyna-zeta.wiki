## Name
XcPanel

## Description
An XcPanel is a container, that can contain different other components. It helps to structure different data that belong together. It splits into a header, a section and a footer and can be used in a recursive way.

## Structure
* `<header ...>`: Describes the top of the Panel. It usually contains a title and some buttons (e. g. to reload the content). The sub elements can be positioned with the css classes `items-left`, `items-center` and `items-right`.
* `<section ...>`: The majority of space will be consumed by the section. Often css classes like `strech` and `scroll` will be used in this element. The class `strech` defines that the element should occupy as much width and height as possible. If the content is larger than the view, the class `scroll` should be set.
* `<footer ...>`: Like the header but at the bottom of the panel.

## Example Implementation
```html
 <xc-panel>
     <header>
         <!-- Not necessarily h2. Choose whatever headline tag fits best in your context -->
         <h2 class="items-left">
             Title
         </h2>
         <div class="items-right">
             <xc-button>Do Something</xc-button>
         </div>
     </header>
     <section class="stretch scroll">
         <div class="items-row">
             ...
         </div>
         ...
     </section>
     <footer class="items-right">
         <xc-button>Close</xc-button>
     </footer>
 </xc-panel>
```

