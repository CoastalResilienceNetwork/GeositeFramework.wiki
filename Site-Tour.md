The Site Tour is configured in html and directly references elements on the page.  You can modify the text by editing the file /Views/Shared/TourInfo.cshtml in the root app directory.

the `<li data-tourtarget>` attribute specifies which element to associate the text defined in the following `<div>`.  

In this example the .sidebar element will have the following text associated with it in the tour.

```html
    <li class="tlypageguide_right" data-tourtarget=".sidebar">
        <div>
            Each item listed in the sidebar is a mini "app" that lets you explore tools and data on the map.  You can have multiple apps running at the same time, simply minimize the app popup.  Hover over any app in the list to see a short description of what it can do.
        </div> 
    </li>
```