When this app is deployed using the docker-compose config in korerorero-reverse-proxy it is served from `/front-end` rather than the root `/`.

This breaks some assumptions about where things will be in the file hierarchy. 

To counter this we need to tell the framework that some of the assets are located somewhere other than root `/`.

To do this we set `SELF_PATH` in .env like so:

<details>
  <summary>/.env</summary>
  
  https://github.com/nzcodarnoc/korerorero-reverse-proxy/blob/v0.3.2/front-end.env.example
</details>

```bash
SELF_PATH=/front-end/
# other env variable omitted for clarity #
```

Then, over in `next.config.js` we can tell the framework about the novel path.

<details>
  <summary>/next.config.js</summary>
  
  https://github.com/nzcodarnoc/korerorero-front-end/blob/v0.3.1/next.config.js
</details>

```javascript
/* code omitted for clarity, see the source file for all the details */
module.exports = {
  /* */
  assetPrefix: process.env.SELF_PATH,
  publicRuntimeConfig: {
    SELF_PATH: process.env.SELF_PATH,
  /* */
  }
};
```



__