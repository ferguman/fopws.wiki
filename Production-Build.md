Assumes that one is using the vue.js CLI to build.  Run the following commands on your fopdcw production build machine which would be something such as your development laptop or a dedicated build machine.

```npm run build``` - builds the fopdcw in production mode and puts the files into the dist directory.

```scp -r dist/ [user_name]@[server_url]:~/[fopdw server director]/``` - copies the build files directory from your client machine to the server.