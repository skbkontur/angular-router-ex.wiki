## Presistent (Sticky) Routes

Sometimes you have a heavy page in your app (i.e. WebGL visualisation) and it is time consuming to destory it when navigating away and recreate it when user returns to it. Presistent (or sticky) route can be a solution. Such routes are created once, when user navigates there for the first time, and remain in memory if user navigates away. When user returns to such page later, it can be displayed almost instantly.

To create such route, implement `IReusableRouterComponent` in your component and  specify  `reuseRouteStrategy` as `reuseRouteStrategy.STICKY`
``` typescript
@Component({
  selector: 'sticky',
  template: `<h1 tid="page-title">Sticky page</h1>`
})
export class StickyComponent implements IReusableRouterComponent{

  reuseRouteStrategy = ReuseRouteStrategy.STICKY;
  ...
}
```

## Cache Back Routes

When user presses back button in browser, the router unloads current route and loads previous route. This can take some time. However, we can cache previous route and use it if user presses back button, displaying it almost instantly. If the user navigates further, the current route is cached and the previous cached route is destroyed.

If you want to create a route that is cached for back navigation, implement `IReusableRouterComponent` in your component and  specify  `reuseRouteStrategy` as `reuseRouteStrategy.CACHEBACK`


## Cached Routes hooks

There are hooks for cached components to determine when a route is cached and when it is reused. It is described in `IReusableRouterComponent` interface.

```typescript
@Component({
    selector: 'cache-back',
    templateUrl: './cache-back.html'
})
export class CacheBackComponent implements IReusableRouterComponent{
    reuseRouteStrategy = ReuseRouteStrategy.CACHEBACK;
    onRouteCached() {
        console.log('cache back detached');
    }
    onRouteReused() {
        console.log('cache back attached');
    }
    ...
}
```