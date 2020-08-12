When this app is deployed using the docker-compose config in korerorero-reverse-proxy it is served from `/front-end` rather than the root `/`.

This breaks some assumptions about where things will be in the file hierarchy. 

To counter this we need to tell the framework that some of the assets are located somewhere other than root `/`.

To do this we set `SELF_PATH` in .env like so:

<details>
  <summary>.env</summary>
  
  https://github.com/nzcodarnoc/korerorero-reverse-proxy/blob/v0.3.2/front-end.env.example
</details>

```bash
SELF_PATH=/front-end/
# other env variable omitted for clarity #
```

Then, over in `next.config.js` we can tell the framework about the novel path.

<details>
  <summary>next.config.js</summary>
  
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
This does two things. Firstly, [[assetPrefix|https://nextjs.org/docs/api-reference/next.config.js/cdn-support-with-asset-prefix]] is a config option designed to have assets served from a CDN, but it is equally able to be a host subdirectory.

Secondly, adding [[publicRuntimeConfig|https://nextjs.org/docs/api-reference/next.config.js/runtime-configuration]] makes `SELF_PATH` available in the browser environment. Though next.js supports [[.env variables|https://nextjs.org/docs/basic-features/environment-variables]] out-of-the-box by adding them to `process.env`, `process` is only available in the server node.js environment. Using `publicRuntimeConfig` exports them to the browser environment too.

The reason for this is that occasionally a Javascript library will require the creation of a link to a server side resource, outside of the build process. For example, in creating a socket to stream audio from the users mic, to the text recognition server, a service worker is created and that worker is outside of the build. Here's the example:

<details>
  <summary>utils.ts</summary>
  
  https://github.com/nzcodarnoc/korerorero-front-end/blob/v0.3.1/src/utils.ts
</details>

```typescript
import getConfig from "next/config";
const { publicRuntimeConfig } = getConfig();
/* code omitted for clarity, see the source file for all the details */
export const STATIC_PATH = publicRuntimeConfig.SELF_PATH;
/* */
```

<details>
  <summary>Recognizer.js</summary>
  
  https://github.com/nzcodarnoc/korerorero-front-end/blob/v0.3.1/src/components/Recognizer.js
</details>

```javascript
/* code omitted for clarity, see the source file for all the details */
import { RECOGNIZER_HOST, RECOGNIZER_PATH, STATIC_PATH } from "../utils";
/* */
const DOWNSAMPLING_WORKER = STATIC_PATH + 'downsampling_worker.js';
/* */
```

In the examples above `STATIC_PATH` is set by calling [[getConfig()|https://nextjs.org/docs/api-reference/next.config.js/runtime-configuration]] and getting the value of `SELF_PATH`.

To be honest, dear reading, I cannot see the advantage of renaming the variable, but me-in-the-past thought it was a good idea. 