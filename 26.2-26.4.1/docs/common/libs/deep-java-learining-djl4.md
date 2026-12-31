---
description: A library for training and using AI
icon: brain-circuit
---

# Deep Java Learining (djl)

## Device selection

The mod chooses PyTorch based on the CUDA runtime detected by DJL. The maximum CUDA version shown by `nvidia-smi` can differ from the installed runtime.

| Detected CUDA runtime | PyTorch | Device |
| --- | --- | --- |
| 12.8 or newer | 2.7.1 | GPU (cu128) |
| 12.4–12.7 | 2.5.1 | GPU (cu124) |
| 11.7–12.3 | 1.13.1 | GPU (cu117) |
| Older or unavailable | 2.7.1 | CPU |

On Linux, cu117 requires cuDNN 8. The mod selects CPU if that library is missing. DJL uses the CPU if no compatible GPU build exists or the GPU computation check fails. The first run needs internet access to download native libraries into `config/neoscripts/djl_cache`. To force CPU mode, start Minecraft or the server with the JVM option `-DPYTORCH_FLAVOR=cpu`.

### `get_model_info(id)`

Returns a table with `id`, `device` and, when known, `input_shape`. Returns `nil` for an unknown model.

```lua
-- Run as a Neo-Scripts client script. The first run downloads PyTorch.
-- Expected console output includes cpu() or gpu(0).
local djl = require("djl")
local id = "device_check"
djl.create_model(id, {input_size = 2, layers = {4}, output_size = 1, mode = "regression"})
print("DJL device = " .. djl.get_model_info(id).device)
djl.train(id, {epochs = 1, batch_size = 2}, {
    inputs = {{0, 1}, {1, 0}},
    labels = {1, 1}
})
print("Prediction after one epoch = " .. djl.predict(id, {0, 1})[1])
djl.close(id)
```

## `create_model(id, model_config)`

**Parameters:**

* `id` (string).
* `model_config` (table).

**Return:**&#x20;

* table

**Example Usage:**

```lua
local djl = require("djl")
local model_config = {
		input_size = 4,
		output_size = 2,
		layers = {16, 8},
		mode = "classification" -- or regression
}
local model_info = djl.create_model("custom_net1", model_config)
```


## `train(id, train_config, train_data, test_data)`

**Parameters:**

* `id` (string).
* `train_config` (table).
* `train_data` (table)
* `test_data` (table)

**Return:**&#x20;

* boolean

**Example Usage:**

```lua
local djl = require("djl")
local train_data = {
		inputs = {
			{0, 0, 0, 0},
			{0, 0, 0, 1},
			{0, 1, 0, 0},
			{1, 1, 1, 1},
			{1, 0, 1, 1},
			{0, 1, 1, 1},
			{0, 0, 0, 0},
			{1, 1, 0, 1} 
		},
		labels = { 0, 0, 0, 1, 1, 1, 0, 1 }
}
local train_config = {
		epochs = 200,
		lr = 0.01,
		batch_size = 2,
		output_size = 2
}
local function onEpoch(epoch)
		print("Epoch: " .. epoch)
end
local success = djl.train("custom_net1", train_config, train_data, onEpoch)
```


## `save_model(id, path)`

**Parameters:**

* `id` (string).
* `path` (string)

**Return:**&#x20;

* boolean

**Example Usage:**

```lua
local djl = require("djl")
djl.save_model("custom_net1", "models/custom_net")
```


## `load_model(id, path, model_config)`

**Parameters:**

* `id` (string).
* `path` (string)
* `model_config` (table)

**Return:**&#x20;

* boolean

**Example Usage:**

```lua
local djl = require("djl")
local model_config = {
		input_size = 4,
		output_size = 2,
		layers = {16, 8},
		mode = "classification" -- or regression
}
local success = djl.load_model("custom_net1", "models/custom_net", model_config)
```


## `predict(id, data)`

**Parameters:**

* `id` (string).
* `data` (table)

**Return:**&#x20;

* boolean

**Example Usage:**

```lua
local djl = require("djl")
local test = {1,0,0,0}
local pred = djl.predict("custom_net1", test)
```


## `close(id)`

**Parameters:**

* `id` (string).

**Return:**&#x20;

* boolean

**Example Usage:**

```lua
local djl = require("djl")
djl.close("custom_net1")
```

