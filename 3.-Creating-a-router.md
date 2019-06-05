### Router basic code
To create a router, open your main file (f.e. "main.js") and add the following code:

```javascript
import {Router} from 'svelte-easyroute-<BUILDER>'
  export var router = new Router({
  mode: "hash", // "hash" or "history"
  routes:[
		{
			path: '/',
			component: Index,
			name: 'Index'
		},
		{
			path: '/about/me',
			component: About,
			name: 'About me'
		}
  	]
})
```
"mode" key allows you to specify the navigation mode:
* "hash": based on everything that comes after the "#" sign in the URL (window.location.hash)
* "history": based on [History API](https://developer.mozilla.org/en-US/docs/Web/API/History_API)

### Creating routes
"routes" key is array of registered routes. In the example above we defined two routes. Link "//yoursite.com/#/" will lead to Index component, and link "//yoursite.com/#/about/me" - to About component. 

### Last step
After doing everything above, in your App class declaration, in "props" section, add new prop:
```javascript
props: {
		//your props
		...
		router
}
```