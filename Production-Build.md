# Deploy the fopwc Files on the Server

Assumes that one is using the vue.js CLI to build.  Run the following commands on your fopdcw production build machine which would be something such as your development laptop or a dedicated build machine.

```npm run build``` - builds the fopdcw in production mode and puts the files into the dist directory.

```scp -r dist/ [user_name]@[server_url]:~/[fopdw server director]/``` - copies the build files directory from your client machine to the server.

# Deploy the latest fopws Files on the Server

```git pull``` - This pulls all the newest files into the server.

```source venv/bin/activate``` - Enter the Python virtual envirnoment. FYI your environement directory name may vary.
Install any missing Python packages. There is currently know automatic way to do this.

# Local Install Configuration

- Review configuration files and modify if necessary

# System Configuration

- nginx configuraiton - change if necessary 