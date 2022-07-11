The components that make up Mosaic can be deployed in several different ways. See also [[Architecture]] for a more in-depth look at how the components work together.

# Editor-only

The Mosaic web app is a pure JS application that can store schematics inside the browser in IndexDB/PouchDB, and optionally synchronize with a CouchDB database server. The [online demo](https://nyancad.github.io/Mosaic/app) on the home page is such an installation that talks to a Cloudant instance.

In this scenario it is possible to draw, share, and collaborate on schematics, but there is no simulator available. It is however possible to synchronize with a CouchDB database that can later be used in an environment with a simulator, such as the other options documented below. This allows you to start drawing with zero barrier to entry, and switch to a more elaborate installation later.

Installing the editor this way is as simple as putting the [files](https://github.com/NyanCAD/Mosaic/tree/gh-pages/app) on a webserver.