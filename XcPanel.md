## Name
XcPanel

## Description
An XcPanel is a container, that can contain different other components. It help to structure different data, that belong together. It split into header, section and footer and can be used in a recursive way.

## Structure
* `<header ...>`: Describes the top of the Panel. It usally contains a titel or some buttons, like refreshing. The subelements can be positioned with the css classes items-left, items-center and items-right
* `<section ...>`: The majority of space will be consumed by the section. Often CSS classes like strech and scroll will be used in this element. The class strech defines, that the element should use full width and height left. If some need a scrollbar, then he can use the css class scroll.
* `<footer ...>`: footer is like header, beside it is at the bottom of the panel.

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

