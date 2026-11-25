# Overview

GameDataStream is a subclass of [QDataStream](https://doc.qt.io/qt-6/qdatastream.html), Qt's binary serialization class. It was created primarily to aid in editing video game assets across multiple platforms.

In QDataStream, support for working with pointers and strings is limited. GameDataStream adds standard reading/writing of pointers using the same syntax as any other supported type. It also adds support for Latin-1/ASCII strings and pointers to them (C strings).

# Basic usage

If you haven't already, see the [usage](https://github.com/burninrubber0/GameDataStream/blob/main/README.md#usage) section of the readme for how to add GameDataStream to your project.

Each game build, along with its assets, targets a specific platform. When constructing a GameDataStream instance, choose that target platform:

```cpp
auto file = QFile("C:\\Example.bin");
auto stream = GameDataStream(&file, GameDataStream::Platform::PC64);
```

The constructor calls `setPlatform()`, which sets up the stream to use the target platform's byte order and bit width. If the asset doesn't match those defaults, `setByteOrder()` and `setBitWidth()` can change the behavior of the stream without changing the platform.

From there, reading and writing is similar to QDataStream:

```cpp
struct ExampleStruct {
  int32_t miNumIds = 0;
  uint32_t* mauIds = nullptr;
  QList<uint32_t> ids;
  void read(GameDataStream& stream) {
    stream >> miNumIds;
    stream >> mauIds;
    auto pos = stream.pos();
    if (!stream.seek(mauIds))
      return;
    for (int i = 0; i < miNumIds; i++) {
      // T read() provided by GameDataStream. Equivalent to doing:
      // uint32_t tmp = 0;
      // stream >> tmp;
      // ids.append(tmp);
      ids.append(stream.read<uint32_t>());
    }
    stream.seek(pos);
  }
  void write(GameDataStream& stream) {
    stream << static_cast<int32_t>(ids.size());
    // Assuming mauIds is the same or has been set by you.
    // You could also use reinterpret_cast<uint32_t*>(stream.size()) to set it to the EOF.
    stream << mauIds;
    auto pos = stream.pos();
    if (!stream.seek(mauIds))
      return;
    for (int i = 0; i < ids.size(); i++)
      stream << ids[i];
    stream.seek(pos);
  }
};
```

There are various helper functions, some of which are used in the example above. See the [member documentation](https://github.com/burninrubber0/GameDataStream/wiki/Member-Documentation).

# Limitations and future updates

* String handling will be expanded upon in future releases. Support for UTF-8, UTF-16, and UTF-32 is planned.
* Further platforms can be added on request. Currently, only 32-bit and 64-bit platforms are supported, but supporting others is feasible.
* QDataStream natively supports serializing "[more complex data](https://doc.qt.io/qt-6/qdatastream.html#details)". Combined with the changes made by GameDataStream, it may be possible to serialize structures solely using their definition, without boilerplate read/write functions. Alternatively, C++26 reflection may be able to accomplish the same. If this proves to be the case, it will likely be featured in a future release.
