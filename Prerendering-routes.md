Sometimes the content on page is loaded and rendered in batches, witch can lead to blinking, fast layout changes and impact user experience. To improve this scenario, you can use route prerendering. If a navigation to a prerendable route is performed, router creates corresponding component, but do not place it in the outlet before route prerender promise is resolved, giving it time to initialize. This leads to a small delay in navigation, but can improve overall experience. If the prerender promise is not resolved in 500ms, the component will be placed in outlet by fallback.


To create prerendable route, implement `IPrerenderRouterComponent` interface in your component by creating a `routePrerender(): Promise<any>;` method.

Example

``` typescript

@Component({
    selector: 'prerender',
    template: `<h1>Prerender page</h1>
    <p>{{prerenderText}}</p>`
})
export class PrerenderComponent implements IPrerenderRouterComponent {
    prerenderText: string;
    routePrerender(): Promise<any> {
        this.prerenderText = "prerendered";
        return new Promise(resolve => setTimeout(resolve, 3000));
    }
}
```
Demo without prerender:

[[ https://puu.sh/xbiVN/842f39e899.gif | height = 418px ]]


Demo with prerender:

[[ https://puu.sh/xbiVQ/e8dc63a190.gif | height = 418px ]]