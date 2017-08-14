To track route parameters, i.e. `/items/:id`, where id is a parameter, you can use RouteContext API by injecting `RouteContext` in your component. Please note, that it can only be injected from inside of router outlet.

## routeParams Observable

``` typescript
routeParams: Observable<Params>
type Params = {[key: string]: string};
```

subscribing to this observable gives you updates for route params.

Example:
``` typescript
@Component({
    selector: "items-page",
})
export class ItemsPageComponent implements OnInit {

constructor(private route: RouteContext) {

}

ngOnInit() {
        this.route.routeParams
            .map(p => p["id"])
            .distinctUntilChanged()
            .subscribe(id => {
                this.loadItem(id);
            });
   }
   ...
}
```


## routeParams Snapshot
Use route params snapshot for synchronous one-time access
i.e. for url /items/45/domain/fruit
``` typescript
let itemDomain = this.route.routeParamsSnapshot["domain"];
// itemDomain  == 'fruit'
```