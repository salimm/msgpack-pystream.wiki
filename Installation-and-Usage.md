## Installation
Msgpackstream can be installed using pip and is supports both python 2.x and 3.x
```bash
    pip install msgpackstream
```

## Usage

Simple msgpackstream usage is to unpack an inputstream

```python
    from msgpackstream.stream import unpack
    ..
    ..
    events = unpack(instream, buffersize)
```
The instream is an inputstream and buffersize is an int value indicating the buffer size to read from the stream. While, the method allows passing the buffersize, this argument is optional and the default value is 1000.

A more flexible way of using msgpackstream is to use the StreamUnpacker class as shown bellow:

```python
    from msgpackstream.stream import StreamUnpacker
    ..
    ..
    unpacker = StreamUnpacker()
    data = buff.read(5)
    while data:
       unpacker.process(data)
       events = unpacker.generate_events()
       for event in events:
          print(event)   
       data = buff.read(5)                              
    ...
```

Each event is a tuple of 4 different information inspired by [ijson](https://github.com/isagalaev/ijson) JSON library that can be processed as followed additional to using index:

```python
    for prefix, eventtype, formattype, value in events:
        print(eventtype)
```

THe prefix is an array of string indicating the path recursive path to the current segment. For example in a map the prefix will contain the name of the property for the property value segment. Eventtype is an enum contain the type of deserialization event. Formattype, corresponds to the type of  the segment based on the [official documentation](https://github.com/msgpack/msgpack/blob/master/spec.md). Finally value contains the value if the event type is VALUE, MAP_PROPERTY_NAME or EXT. 

## Examples

There are two sources of examples. Nearly all format types and useful combinations are included in unit tests that can be used as examples of using msgpackstream. Additionally, I will provide a few examples below on using [msgpack](https://github.com/vsergeev/u-msgpack-python) for serialization and msgpackstream for deserialization.

### Example 1:

```python
import umsgpack
from msgpackstream.stream import unpack
from _io import BytesIO

bdata = umsgpack.packb({u"compact": True, u"schema": 0})

buff = BytesIO()
buff.write(bdata)
buff.seek(0)

events = unpack(buff)
for event in events:
   print(event)

```

The output will be:

```
([], <EventType.MAP_START: 4>, <FormatType.FIXMAP: <msgpackstream.format.Format instance at 0x103f36d88>>, None)
([], <EventType.MAP_PROPERTY_NAME: 6>, <FormatType.FIXSTR: <msgpackstream.format.Format instance at 0x103f48560>>, 'compact')
(['compact'], <EventType.VALUE: 1>, <FormatType.TRUE: <msgpackstream.format.Format instance at 0x103f48680>>, True)
([], <EventType.MAP_PROPERTY_NAME: 6>, <FormatType.FIXSTR: <msgpackstream.format.Format instance at 0x103f48560>>, 'schema')
(['schema'], <EventType.VALUE: 1>, <FormatType.POS_FIXINT: <msgpackstream.format.Format instance at 0x103f368c0>>, 0)
([], <EventType.MAP_END: 5>, <FormatType.FIXMAP: <msgpackstream.format.Format instance at 0x103f36d88>>, None)
```

### Example 2
The same code using StreamUnpacker class would look like:

```python
import umsgpack
from msgpackstream.stream import StreamUnpacker
from _io import BytesIO

bdata = umsgpack.packb({u"compact": True, u"schema": 0})

buff = BytesIO()
buff.write(bdata)
buff.seek(0)

unpacker = StreamUnpacker()
data = buff.read(5)
while data:
   unpacker.process(data)
   events = unpacker.generate_events()
   for event in events:
      print(event)   
   data = buff.read(5)
```
