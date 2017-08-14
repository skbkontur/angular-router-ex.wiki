To track query parameters, i.e. `/search?q=angular`, where `q` is a parameter, inject `Router` and use `queryParams` observable or `queryParamsSnapshot` property. They are also available from `RouteContext`.

``` typescript
queryParams: Observable<QueryParams>;
export type QueryParams = {[id: string]: QueryParam};
export type QueryParam = string|boolean|Array<string|boolean>;
```
if `QueryParam` is an array it means this parameter is repeated in url i.e. `/order?parts=321&parts=463&parts=754` maps to
`{parts: ["321","463","754"]}`. Boolean value is for parameters which exist without value: `/order?create` maps to `{create:true}`


## queryParams Observable

Use observable to get async query params updates

``` typescript 
@Component({
    selector: "search-page",
    templateUrl: "./serp-page.html"
})
export class SerpPageComponent OnInit {
    constructor(private router: Router, {
    }

    ngOnInit() {
        this.routerCtx.queryParams.subscribe((params) => {
            {q, scope} = params;
            this.makeSearchQuery(q, scope);
        });
    }
    ...
}
```

## queryParams snapshot

Use query params snapshot for synchronous one-time access i.e. for url `/items/45?action=fullView`
``` typescript 
let action = this.router.queryParamsSnapshot["action"];
// action == 'fullView'
```
