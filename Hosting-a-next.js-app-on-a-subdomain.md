When this app is deployed using the docker-compose config in korerorero-reverse-proxy it is served from `/front-end` rather than the root `/`.

This breaks some assumptions about where things will be in the file hierarchy. 

To counter this we need to tell the framework that some of the assets are located somewhere other than root `/`.

To do this we set `SELF_PATH` in .env like so:

```bash
SELF_PATH=/front-end/
# other env variable omitted for clarity #
```
<details>
  <summary>Source</summary>
  
  _https://github.com/nzcodarnoc/korerorero-reverse-proxy/blob/v0.3.2/front-end.env.example_
</details>

__