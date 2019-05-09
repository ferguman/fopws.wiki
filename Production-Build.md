Assumes that one is using the vue.js CLI to build.

```npm run build``` - builds the fopdcw in production mode and puts the files into the dist directory.

```scp -r dist/ [user_name]@[server_url]:~/[fopdw server director]/``` copy the built file directory from your client machine to the server.