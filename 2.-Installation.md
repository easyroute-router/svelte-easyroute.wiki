Svelte Easyroute can be found in two configurations: for WEBPACK builder and for ROLLUP builder. This caused by difference in .svelte files loader in this two builders. I hope that with passing of time I will find solution for this problem. 

To install router, in your project directory run the following command:
```bash
npm install --save svelte-easyroute-<BUILDER>@latest
```
Replace <BUILDER> with "webpack" or "rollup" (without quotes).