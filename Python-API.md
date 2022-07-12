# Table of Contents

* [pyttoresque](#pyttoresque)
* [pyttoresque.app](#pyttoresque.app)
* [pyttoresque.app.main](#pyttoresque.app.main)
* [pyttoresque.netlist](#pyttoresque.netlist)
  * [StatusError](#pyttoresque.netlist.StatusError)
* [pyttoresque.simserver](#pyttoresque.simserver)
  * [connect](#pyttoresque.simserver.connect)
  * [loadFiles](#pyttoresque.simserver.loadFiles)
  * [read](#pyttoresque.simserver.read)
  * [stream](#pyttoresque.simserver.stream)
  * [readAll](#pyttoresque.simserver.readAll)
* [pyttoresque.analysis](#pyttoresque.analysis)
* [pyttoresque.api](#pyttoresque.api)
* [pyttoresque.api.examples.blink\_multisim](#pyttoresque.api.examples.blink_multisim)

<a id="pyttoresque"></a>

# pyttoresque

<a id="pyttoresque.app"></a>

# pyttoresque.app

<a id="pyttoresque.app.main"></a>

# pyttoresque.app.main

<a id="pyttoresque.netlist"></a>

# pyttoresque.netlist

<a id="pyttoresque.netlist.StatusError"></a>

## StatusError Objects

```python
class StatusError(ClientError)
```

Non-200 response

<a id="pyttoresque.simserver"></a>

# pyttoresque.simserver

<a id="pyttoresque.simserver.connect"></a>

#### connect

```python
async def connect(host, port=5923, simulator=Ngspice, autostart=True)
```

Connect to a simulation server at the given `host:port`,
which should be a `simulator` such as `Ngspice` or `Xyce`.

If `host` is set to "localhost" and no server is running,
we will attempt to start one automatically,
unless `autostart=False`.

<a id="pyttoresque.simserver.loadFiles"></a>

#### loadFiles

```python
def loadFiles(sim, *names)
```

Load the specified filenames into the simulation server.
The first file is the entrypoint for the simulator.
Returns a handle to run simulation commands on.

For in-memory data, directly call `sim.loadFiles`.
The data should be of the form `[{"name": name, "contents": contents}]`

For files already present on the simulator use `sim.loadPath`.

<a id="pyttoresque.simserver.read"></a>

#### read

```python
async def read(response, io=stdout)
```

Read one chunk from a simulation command

<a id="pyttoresque.simserver.stream"></a>

#### stream

```python
async def stream(response,
                 streamdict,
                 newkey=lambda k: None,
                 io=stdout,
                 suffix="")
```

Stream simulation data into a Buffer (DataFrame)

<a id="pyttoresque.simserver.readAll"></a>

#### readAll

```python
async def readAll(response, io=stdout, suffix="")
```

Read all the simulation data from a simulation command.

<a id="pyttoresque.analysis"></a>

# pyttoresque.analysis

<a id="pyttoresque.api"></a>

# pyttoresque.api

<a id="pyttoresque.api.examples.blink_multisim"></a>

# pyttoresque.api.examples.blink\_multisim

