# Deploy the fopwc Files on the Server

If you are hosting client code on the server (for example you are using fopdwc and wish to store it's code at the same URL that his hosting fopws) then you need to keep the server up to date with the latest client code. This section contains instructions for updating the server with the fopwc client client code.  It can be skipped if it does not apply.

[[fopwc Deployment|https://github.com/ferguman/fopwc/wiki/Server-Deployment/_edit]]

# Deploy the latest fopws Files on the Server

```git pull``` - This pulls all the newest files into the server.

```source venv/bin/activate``` - Enter the Python virtual envirnoment. FYI your environement directory name may vary.
Install any missing Python packages. There is currently no automatic way to do this.

# Local Install Configuration

- Review configuration files and modify if necessary

# System Configuration

- nginx configuraiton - change if necessary 