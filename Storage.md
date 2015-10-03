# Key Storage
Conditum is heavily inspired by [LevelDB](https://github.com/google/leveldb) and the [LevelUp](https://github.com/Level/levelup) community. As such, it is recommended that LevelDB, or an abstraction with a similar API, is used as the storage engine for data persistence.

## Restricted keys
Conditum relies on the `\x01\xFF` sequence in order to store `last updated` information on keys, as such, containing this sequence in a key is illegal and MUST throw an exception if a user attempts to perform an operation involving it. As well, keys should be ASCII characters.

## Values
Values will be sent over the wire as Unicode (utf-8) strings, but it is up to the implementation to decide how the storage should be done, and it is encouraged to provide wrappers for serializing complex data structures for storage.

## Namespacing
Since the storage is likely to be based around LevelDB, any patterns for namespacing for it will also apply to namespacing in Conditum. An excellent gist on how one should namespace can be found [here](https://gist.github.com/hij1nx/5730859). The summary is that you should characters closer to the start, or end, of the ASCII range for separating sections and for doing range queries. `~` appears to be a pretty good choice for this.

**TODO: More notes on how to store timestamps and what LevelDB operations are needed.**