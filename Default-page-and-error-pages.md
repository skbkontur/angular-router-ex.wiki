## Default Route

To define default route, declare a route with empty path
``` typescript 
{path: "", component: HomeComponent},
```
This route will be used if url path is empty

## Not Found Route

For urls that cannot be matched to any other routes a Not Found route can be provided
``` typescript
{path: "**", component: NoContentComponent},
```
Use this to create a 404 page.

## Navigation Error Route

For cases when an error is occured during navigation (i.e. cannot retrieve lazy loaded module) a Error route can be declared.
```typescript
{path: "##", component: ErrorNavigationComponent},
```
This can be used to create error pages or offline pages for applications with service worker.



