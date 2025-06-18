# Capability driver: Quick start quide

This page provides a quick start guide for capability drivers. Please refer to main terms of the [Universal Agent](/universal_agent/universal_agent) to be in the right context.

## Driver interface

You can find the driver interface [here](https://github.com/infraguys/gcl_sdk/blob/master/gcl_sdk/agents/universal/drivers/base.py) every method has a docstring with short description and they won't be duplicated here.

## Quick start

If you are reading this section, it means you would like to write your capability driver and that's great! As you already read a driver needs to work with data plane part and translate results to the Universal Agent via such abstraction as `Resource`. Let's imagine a simple problem we would like to solve for this quick start and write a driver for it. For instance, our driver should keep files in a particular directory. For simplicity we assume all files are empty, no nested directory and so on. We only need presence of these files in the particular directory. Let's start.

### Register capability

The first step is to specify capabilities or kinds the driver works with. The capabilities are defined as a list of strings. For example, if we want to work with files we can register the `file` capability.

```python
def get_capabilities(self) -> list[str]:
    """Returns a list of capabilities supported by the driver."""
    return ["file"]
```

### Work with data plane

The data plane is a particular directory in our case. Let's say it's stored in the `self.work_dir` variable. Don't worry about initialization we will cover it later.

The first method we need to implement is `create`. The signature is as follows:

```python
def create(self, resource: models.Resource) -> models.Resource:
    """Creates a resource."""
```

The agent sends `resource` to the driver to create _something_, in our case it's a file. The actual data is stored in the `resource.value` field. It's an ordinary `dict` and we can assume if somebody wants to create a file, he will send a file name. In other words the `resource.value` may look like this:

```json
{
    "name": "test.txt"
}
```

