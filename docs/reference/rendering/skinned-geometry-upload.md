# Skinned geometry upload

Before a skinned model is drawn, the game copies its vertex and index data
into buffers for the graphics device. For most models this happens once. The
fur on a leader head is the exception: the game treats its data as changing all
the time, so it copies the data again every time the fur is prepared for a
draw, even when nothing moved since the previous copy. The addresses and limits
are in the
[upload manifest](../../../manifests/skinned-upload-volatile-data.json).

## Data states

Geometry data carries a 16 bit word at `+0x34`. Its high nibble says how often
the data changes and its low 12 bits say which parts changed.

| High nibble | Meaning for the uploader |
| --- | --- |
| `0x4000` | Static. Skipped once every stream is present. |
| `0x8000` | Volatile. Every part is uploaded on every call. |
| other | The parts in the low 12 bits are uploaded. |

## The uploader

`0x8250D298` receives the buffer set of a skin partition, the geometry data,
the skin, the partition and the shader declaration. It first asks `0x8252BB60`
whether every stream of the buffer set is present. It returns at once only when
that is true, the data is static and the caller did not force an upload.

Otherwise it builds a mask of the parts to upload. Volatile data and forced
calls get the full mask `0xFFF`. The uploader then calls the declaration once
for each stream through vtable `+0x68`, and calls `0x8252E430` for the index
data when the mask asks for it.

The draw preparation function `0x8253A9B0` calls the uploader for geometry
`+0xB8` data, `+0xBC` skin and `+0xD0` declaration, without forcing. The
preparation function `0x8250FE00` is the only caller that forces.

## Leader head fur

Leader setup `0x82DC1E68` collects the objects that use the leader head fur
effect and builds a `0x2C` byte fur object for each through `0x82E11388`. That
function marks the geometry data volatile.

`0x82DC3210` calls the fur update `0x82E10C58` for each fur object with a time
step. The update returns at once when the time step is not above zero.
Otherwise it runs once over the vertices and then sets all 12 change bits.

Because the data is volatile, the uploader does not look at those bits. Each
call uploads every stream again. In one session with such a leader on screen,
the uploader was called about 20 times for each fur update with the same data,
buffer set and declaration.

## Limits

- The stream upload behind vtable `+0x68` and the index function `0x8252E430`
  are not decoded. Whether a call allocates a buffer or writes into the
  existing one is not shown.
- The callers that reach `0x8253A9B0` through its pointer cells are not
  identified, so the number of draws in a frame is not shown here.
- What the fur update writes for each vertex is not decoded.
- No frame time cost follows from the call counts.
