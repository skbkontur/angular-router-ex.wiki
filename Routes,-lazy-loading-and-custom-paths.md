Routes are defined by passing an Array of `Route`s to `RouterExModule.forRoot()` (main module) or `RouterExModule.forChild()` (sub modules) methods.

```typescript
export interface Route {
    path?: string;
    component?: Type<any>;
    matcher?: RouteMatcher;
    canActivate?: CanActivate[];
    canDeactivate?: CanDeactivate[];
    loadModule?: LoadModuleCallback|string;
    loadModuleCondition?: LoadModuleCondition;
}

export declare type Routes = Route[];
export declare type RouteMatcher = (url: string, route: Route) => Promise<MatchedRouteResult>;
export declare type LoadModuleCallback = () => Promise<NgModuleFactory<any>>;
export declare type LoadModuleCondition = (url: string) => boolean;


```

* `path` - simple route path template string. Route parameters are prefixed with `:` 
* `component` - component to put in outlet in case current url matches `path`
* `matcher` - can be used to override default route matching logic, see sources for details 
* `canActivate` & `canDeactivate` - route guards similar to angular router implementation 
* `loadModuleCondition` - function to determine module for this route, if it returns true, the module from `loadModule` is loaded. `(url: string) => boolean;`
* `loadModule`- name of lazy-loaded module, or promise returnig a module containing more routes for matching, loaded if `loadModuleCondition` matches

## Examples
Syncronous route with parameter
``` typescript
{path: "/item/:id", component: ItemComponent},
```

Async route, loads extra module via webpack require.ensure
``` typescript
    {
        path: "/detail", 
        loadModule: () => {
            return new Promise(resolve => {
                require.ensure([], () => {
                    resolve(require("./+detail/detail.module")["DetailModule"]);
                }, "detail");
            })
        },
        loadModuleCondition: url => (url.indexOf("/detail") === 0),
    },
```

routes inside details module
``` typescript
  {path: '/detail', component: DetailComponent, canDeactivate: [DetailPageGuard]},
  {path: '/detail/extra/:id', component: DetailExtraComponent}
```

