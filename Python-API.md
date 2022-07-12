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

This module handles communication with a simulation server.
The underlying protocol is described in https://github.com/NyanCAD/SimServer/blob/main/Simulator.capnp

Basic usage of this module:
```
con = await connect("localhost", simulator=Xyce)
fs = loadFiles(con, "test.cir")
res = fs.commands.run(["V(*)", "I(*)"])
print(await readAll(res))
```

For streaming plots, have a look at `holoviews.streams.Buffer` and https://holoviews.org/user_guide/Streaming_Data.html.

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

`streamdict` is a dictionary, where Buffers are added as needed.
This is done because some simulation commands have multiple results.

The `newkey` function is called when a new Buffer is added.

Additionally, a custom "file-like" object can be passed for logging,
and a suffix can be passed that is appended to the dictionary key.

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

