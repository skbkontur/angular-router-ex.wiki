# Navigating via API and links decorator

To navigate between pages using angular-router-ex you can use provided HandleHrefNavigation directive to process ```<a href="...">``` links in templates or call ```navigateByUrl```.

## navigateByUrl

Call this method when you need to navigate to another page in your application
``` typescript
navigateByUrl(url: string, extras?: NavigationExtras): Promise<any>;
```
Extra parameters:
```typescript
export interface NavigationExtras {
    replaceUrl?: boolean;
    force?: boolean;
}
```


* replaceUrl - replace current url in browser history (aka redirect, so user cannot return there via back button in browser)
* force - force reload url, even if the route is already loaded now


Exapmle:
``` typescript 
import {Router} from "angular-router-ex";

@Component({
  selector: 'home',
  templateUrl: './home.component.html'
})
export class HomeComponent {

  constructor(private router: Router) {
  }
  navigateToAbout() {
    this.router.navigateByUrl("/about");
  }
```


## HandleHrefNavigation 

This directive looks for anchor links in document body and calls ```navigateByUrl``` on click, passing found href attribute value and preventing default behavior. Empty links, external links (lnking to another host), links with ```target="_blank"``` and some application url schemes are ignored. This behavoir is similar to router in AngularJS (Angular 1).

### Usage
Place the directive somwhere in your top-level component, i.e.
``` typescript
// Top-level component
@Component({
  selector: 'app',
  template: `<nav handleHrefNavigation>
      <a href="/items">
        Item
      </a>
  </nav>`,
...
})
```

All anchor links in application will be processd by HandleHrefNavigation.

