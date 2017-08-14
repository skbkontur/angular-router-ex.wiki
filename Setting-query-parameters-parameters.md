To set query parameters, use Router's `setQuery` or `updateQuery` method and pass `QueryParams` object as argument

```typescript
export type QueryParams = {[id: string]: QueryParam};
export type QueryParam = string|boolean|Array<string|boolean>;

setQuery(p: QueryParams, navigationExtras?: NavigationExtras): Promise<any>;
updateQuery(p: QueryParams, navigationExtras?: NavigationExtras): Promise<any>;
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

Example:
```typescript
import {Router} from "angular-router-ex";
@Component({
  selector: 'querystring',
  template: `<button  (click)="setQueryString()">set query params</button>`
})
export class QuerystringComponent {
  constructor(private router: Router, private routeContext: RouteContext) {}
  
  setQueryString() {
    this.router.setQuery({
      bee: "boo",
      foo: "bar",
    });
  }
}
```

`updateQuery` doesnt reset current parameters, while `setQuery` does. It is also possible to remove specific parameters from url by calling `updateQuery` and passing null as corresponding parameter value, i.e. `this.router.updateQuery({clear:null})` removes `clear` parameter from url.