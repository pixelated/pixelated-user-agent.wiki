There's a couple of layers to dive down here, let's start with the User-Agent itself.

The User Agent itself is built with using npm..., it is usually called through a convenience script called `go`, where `./go XYZ` just maps to the `npm run XYZ` script (`./go build` equals `npm run build`, etc.):

* To build the stylesheets, markup, and templates, run `./go build` ([link to source](https://github.com/pixelated/pixelated-user-agent/blob/master/web-ui/package.json#L34)) from the `web-ui` folder. 
* To do a production packaging, run `./go package` from the `web-ui` folder, which builds the templates & stylesheets, cleans & copies the files, minifies, compiles, and concatenates the Pixelated-portion of the JS code and the libraries. The minified JS is then linked in the markup with by replacing the USEMIN comments ([see this](https://github.com/pixelated/pixelated-user-agent/blob/master/web-ui/package.json#L40))
* To test the User-Agent, run `./go test` from the `web-ui` folder. 
