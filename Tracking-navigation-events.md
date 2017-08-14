There are 3 navigation events available, `NavigationStart`, `NavigationEnd` and `NavigationCancel`. They can be catched via `Router.events` observable.

* `NavigationStart` is called when navigation is started, before route matching or anything else, no properties is available in this event
* `NavigationCancel` is called when requested navigation cannot be completed (no route matcher found of route is guarded). No properties is available in this event now.
* `NavigationEnd` is called after succesful navigation. Several properties available in this event
    * `url: string` - url router navigated to
    * `activatedComponent: ComponentRef<any>` - angular component placed in outlet
    * `routeContext: RouteContext` - route context for completed navigation

Example

```typescript
@Component({
    selector: "url-comp",
    templateUrl: "./url-comp.html",
})
export class UrlComponent implements OnInit {
    private currentActiveUrl: string = "";
    constructor(private router: Router){}

    ngOnInit() {
        this.router.events.subscribe((event) => {
            if (event instanceof NavigationEnd) {
                this.currentActiveUrl = event.url;
            }
        }
    }
}
```