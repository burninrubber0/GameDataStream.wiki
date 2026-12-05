For inherited members, see [QDataStream](https://doc.qt.io/qt-6/qdatastream.html).

# Public Enum Classes

### `Platform`

| Name | Value | Platform              | Date | Byte order | Bit width |
| ---- | ----- | --------------------- | ---- | ---------- | --------- |
| PC32 | 0     | PC (32-bit)           | N/A  | Little     | 32        |
| PC64 | 1     | PC (64-bit)           | N/A  | Little     | 64        |
| PS2  | 2     | Sony PlayStation 2    | 2000 | Little     | 32        |
| GC   | 3     | Nintendo GameCube     | 2001 | Big        | 32        |
| XBOX | 4     | Microsoft Xbox        | 2001 | Little     | 32        |
| X360 | 5     | Microsoft Xbox 360    | 2005 | Big        | 32        |
| PS3  | 6     | Sony PlayStation 3    | 2006 | Big        | 32        |
| WII  | 7     | Nintendo Wii          | 2006 | Big        | 32        |
| PSV  | 8     | Sony PlayStation Vita | 2011 | Little     | 32        |
| WIIU | 9     | Nintendo Wii U        | 2012 | Big        | 32        |
| PS4  | 10    | Sony PlayStation 4    | 2013 | Little     | 64        |
| XB1  | 11    | Microsoft Xbox One    | 2013 | Little     | 64        |
| SW   | 12    | Nintendo Switch       | 2017 | Little     | 64        |
| PS5  | 13    | Sony PlayStation 5    | 2020 | Little     | 64        |
| XBS  | 14    | Microsoft Xbox Series | 2020 | Little     | 64        |
| SW2  | 15    | Nintendo Switch 2     | 2025 | Little     | 64        |

### `BitWidth`

| Name | Value |
| ---- | ----- |
| x32  | 32    |
| x64  | 64    |

### `SeekOrigin`

| Name    | Value |
| ------- | ----- |
| Begin   | 0     |
| Current | 1     |
| End     | 2     |

# Public Functions

## Constructors

### `GameDataStream(Platform platform)`

Constructs a `GameDataStream` using [`QDataStream()`](https://doc.qt.io/qt-6/qdatastream.html#QDataStream) and calls [`setPlatform(Platform)`](#void-setplatformplatform-platform).

### `GameDataStream(QIODevice* d, Platform platform)`

Constructs a `GameDataStream` using [`QDataStream(QIODevice*)`](https://doc.qt.io/qt-6/qdatastream.html#QDataStream-1) and calls [`setPlatform(Platform)`](#void-setplatformplatform-platform).

### `GameDataStream(const QByteArray& a, Platform platform)`

Constructs a `GameDataStream` using [`QDataStream(const QByteArray&)`](https://doc.qt.io/qt-6/qdatastream.html#QDataStream-2) and calls [`setPlatform(Platform)`](#void-setplatformplatform-platform).

### `GameDataStream(QByteArray* a, QIODeviceBase::OpenMode flags, Platform platform)`

Constructs a `GameDataStream` using [`QDataStream(QByteArray*, QIODeviceBase::OpenMode)`](https://doc.qt.io/qt-6/qdatastream.html#QDataStream-4) and calls [`setPlatform(Platform)`](#void-setplatformplatform-platform).

## Settings

### `Platform platform()`

Returns the current [platform](#platform).

### `void setPlatform(Platform platform)`

Sets the [platform](#platform) the stream should use to `platform` and changes the [byte order](https://doc.qt.io/qt-6/qdatastream.html#ByteOrder-enum) and [bit width](#bitwidth) to those used by the platform.

### `BitWidth bitWidth() const`

Returns the current [bit width](#bitwidth).

### `quint32 bitWidthInBytes() const`

Returns the current [bit width](#bitwidth) divided by eight.

### `void setBitWidth(BitWidth bitWidth)`

Sets the [bit width](#bitwidth) the stream should use to `bitWidth`.

## Serialization

### `GameDataStream& operator>>(float& f)`

Reads an unsigned 32-bit integer from the stream, [`bit_cast`](https://en.cppreference.com/cpp/numeric/bit_cast)s it to `float`, sets `f` to the result, and returns a reference to the stream.

This is different to [`QDataStream::operator>>(float&)`](https://doc.qt.io/qt-6/qdatastream.html#operator-gt-gt-8), which uses [`QDataStream::operator>>(double&)`](https://doc.qt.io/qt-6/qdatastream.html#operator-gt-gt-7) if [`floatingPointPrecision()`](https://doc.qt.io/qt-6/qdatastream.html#floatingPointPrecision) is `DoublePrecision` regardless of the fact a `float` was passed.

### `GameDataStream& operator<<(float f)`

[`bit_cast`](https://en.cppreference.com/cpp/numeric/bit_cast)s `f` to `quint32`, writes the result to the stream, and returns a reference to the stream.

This is different to [`QDataStream::operator<<(float)`](https://doc.qt.io/qt-6/qdatastream.html#operator-lt-lt-8), which uses [`QDataStream::operator<<(double)`](https://doc.qt.io/qt-6/qdatastream.html#operator-lt-lt-7) if [`floatingPointPrecision()`](https://doc.qt.io/qt-6/qdatastream.html#floatingPointPrecision) is `DoublePrecision` regardless of the fact a `float` was passed.

### `GameDataStream& operator>>(double& f)`

Reads an unsigned 64-bit integer from the stream, [`bit_cast`](https://en.cppreference.com/cpp/numeric/bit_cast)s it to `double`, sets `f` to the result, and returns a reference to the stream.

This is different to [`QDataStream::operator>>(double&)`](https://doc.qt.io/qt-6/qdatastream.html#operator-gt-gt-7), which uses [`QDataStream::operator>>(float&)`](https://doc.qt.io/qt-6/qdatastream.html#operator-gt-gt-8) if [`floatingPointPrecision()`](https://doc.qt.io/qt-6/qdatastream.html#floatingPointPrecision) is `SinglePrecision` regardless of the fact a `double` was passed.

### `GameDataStream& operator<<(double f)`

[`bit_cast`](https://en.cppreference.com/cpp/numeric/bit_cast)s `f` to `quint64`, writes the result to the stream, and returns a reference to the stream.

This is different to [`QDataStream::operator<<(double)`](https://doc.qt.io/qt-6/qdatastream.html#operator-lt-lt-7), which uses [`QDataStream::operator<<(float)`](https://doc.qt.io/qt-6/qdatastream.html#operator-lt-lt-8) if [`floatingPointPrecision()`](https://doc.qt.io/qt-6/qdatastream.html#floatingPointPrecision) is `SinglePrecision` regardless of the fact a `double` was passed.

### `template <typename T> GameDataStream& operator>>(T*& ptr)`

Reads an unsigned integer (of a width equal to the current [bit width](bitwidth)) from the stream, casts it to `T*`, sets `ptr` to the result, and returns a reference to the stream.

### `GameDataStream& operator<<(const void* ptr)`

Casts `ptr` to an unsigned integer (of a width equal to the current [bit width](bitwidth)), writes the result to the stream, and returns a reference to the stream.

### `GameDataStream& operator>>(char*& ptr)`

Same as [`operator>>(T*&)`](#template-typename-t-gamedatastream-operatort-ptr).

This is different to [`QDataStream::operator>>(char*&)`](https://doc.qt.io/qt-6/qdatastream.html#operator-gt-gt-4), which reads a length specifier followed by the specified number of bytes, appends a null terminator, and sets `s` to the result.

### `GameDataStream& operator<<(const char* ptr)`

Same as [`operator<<(const void*)`](#gamedatastream-operatorconst-void-ptr).

This is different to [`QDataStream::operator<<(const char*)`](https://doc.qt.io/qt-6/qdatastream.html#operator-lt-lt-6), which writes a length specifier followed by the contents of `s`.

### `template <typename T> T read()`

Reads any type supported by `operator>>()` from the stream and returns the value that was read.

### `template <typename T> T peek()`

Same as [`read()`](#template-typename-t-t-read) but does not affect the position.

### `GameDataStream& readSize(size_t& value)`

Same as [`operator>>(T*&)`](#template-typename-t-gamedatastream-operatort-ptr) but using `size_t` instead of `T*`.

Due to conflicts with other overloads, there is no `operator>>()` available for `size_t`.

### `size_t readSize()`

Same as [`readSize(size_t&)`](#gamedatastream-readsizesize_t-value) but returns the value instead of assigning it to an existing variable and returning a reference to the stream.

### `GameDataStream& writeSize(size_t value)`

Same as [`operator<<(const void*)`](#gamedatastream-operatorconst-void-ptr) but using `size_t` instead of `const void*`.

Due to conflicts with other overloads, there is no `operator<<()` available for `size_t`.

### `GameDataStream& readString(QString& string)`

Reads a null-terminated Latin-1 string from the stream into `string` and returns a reference to the stream.

If the file ends before a null terminator is reached, `string` will contain all data up to the EOF.

### `QString readString()`

Same as [`readString(QString&)`](#gamedatastream-readstringqstring-string) but returns the value instead of assigning it to an existing variable and returning a reference to the stream.

### `GameDataStream& readString(QString& string, quint32 length)`

Reads a Latin-1 string of the specified `length` from the stream into `string` and returns a reference to the stream.

### `QString readString(quint32 length)`

Same as [`readString(QString&, quint32)`](#gamedatastream-readstringqstring-string-quint32-length) but returns the value instead of assigning it to an existing variable and returning a reference to the stream.

### `qint64 writeString(const QString& string, bool nullTerminated = false, qint64 length = -1)`

Writes a string to the stream and returns the number of bytes written.

If `nullTerminated` is `true`, a null terminator is written after the string has been written. This is counted in the return value.

If `length` is `-1`, the entire string is written. Otherwise, the specified number of characters is written.

### `GameDataStream& readCString(char*& ptr, QString& str, bool readPtr = true, bool acceptNullptr = false)`

Reads a pointer from the stream into `ptr`, then seeks to the position specified by `ptr`, reads a null-terminated Latin-1 string from the stream into `string`, seeks back to the position the device was at prior to seeking to the position specified by `ptr`, and returns a reference to the stream.

`ptr` is invalid if it is a position beyond the EOF or if it is equal to `nullptr` and `acceptNullptr` is false. If `ptr` is invalid, no string is read.

If `readPtr` is `true`, the pointer is read from the stream into `ptr`. Otherwise, only the string is read.

If `acceptNullptr` is `true`, `0` becomes a valid position for a string to be read from. Otherwise, the position is assumed to be a placeholder and `ptr` is considered invalid.

### `QString readCString(char*& ptr, bool readPtr = true, bool acceptNullptr = false)`

Same as [`readCString(char*, QString&, bool, bool`)](#gamedatastream-readcstringchar-ptr-qstring-str-bool-readptr--true-bool-acceptnullptr--false) but returns the value instead of assigning it to an existing variable and returning a reference to the stream.

If `ptr` is invalid, an empty string is returned.

### `qint64 writeCString(const char* ptr, const QString& string, bool writePtr = true, bool acceptNullptr = false)`

Writes `ptr` to the stream, then seeks to the position specified by `ptr`, writes `string` to the stream with a null terminator appended, seeks back to the position the device was at prior to seeking to the position specified by `ptr`, and returns the number of bytes written.

`ptr` is invalid if it is equal to `nullptr` and `acceptNullptr` is false. If `ptr` is invalid, no string is written.

If `writePtr` is `true`, `ptr` is written to the stream. Otherwise, only the string is written.

If `acceptNullptr` is `true`, `0` becomes a valid position for a string to be written to. Otherwise, the position is assumed to be a placeholder and `ptr` is considered invalid.

### `qint64 readRawData(GameDataStream& stream, quint32 length, qint64 position = -1)`

Reads `length` bytes from `this`, writes them into `stream`, and returns the number of bytes written.

If `position` is `-1`, writing in `stream` will begin at the same position that reading does in `this`. Otherwise, writing begins at `position`.

This function is **not** related to [`QDataStream::readRawData(char*, qint64)`](https://doc.qt.io/qt-6/qdatastream.html#readRawData).

## Shortcuts

Shortcuts to frequently-used functions that would otherwise require typing `device()`.

### `bool open(QIODeviceBase::OpenMode mode)`

Shortcut to [`QIODevice::open(QIODeviceBase::OpenMode)`](https://doc.qt.io/qt-6/qiodevice.html#open).

### `void close()`

Shortcut to [`QIODevice::close()`](https://doc.qt.io/qt-6/qiodevice.html#close).

### `qint64 pos() const`

Shortcut to [`QIODevice::pos()`](https://doc.qt.io/qt-6/qiodevice.html#pos).

### `bool seek(qint64 pos)`

Shortcut to [`QIODevice::seek(qint64)`](https://doc.qt.io/qt-6/qiodevice.html#seek).

Because it causes ambiguity with [`seek(const void*)`](#bool-seekconst-void-ptr), the integer literal `0` is not usable as an argument. Use `0ll` instead.

### `qint64 size() const`

Shortcut to [`QIODevice::size()`](https://doc.qt.io/qt-6/qiodevice.html#size).

## Convenience Functions

### `bool seek(const void* ptr)`

Seeks to the address specified by `ptr`. Returns `true` on success or `false` if an error occurred.

### `bool seek(qint64 offset, SeekOrigin origin)`

Seek to an offset relative to the specified [seek origin](#seekorigin). Returns `true` on success or `false` if an error occurred.

This is based on .NET's [`Stream.Seek(Int64, SeekOrigin)`](https://learn.microsoft.com/en-us/dotnet/api/system.io.stream.seek) method.

### `bool align(qint64 alignment)`

Aligns the cursor to the next position on the specified alignment. Returns `true` on success or `false` if an error occurred.

`alignment` is the number of bytes to align to. It must be a power of 2 and have a value of at least 1.

### `bool alignToBitWidth()`

Aligns the cursor to the next position on the stream's current bit width. Returns `true` on success or `false` if an error occurred.

## Static Public Functions

### `template <typename Tv, typename Ta> Tv aligned(Tv value, Ta alignment)`

Aligns `value` to the next value on the specified `alignment` and returns the result. Both `value` and `alignment` must be [integral](https://en.cppreference.com/cpp/concepts/integral).

`alignment` has the same requirements as in [`align(qint64)`](#bool-alignqint64-alignment).

### `template <typename T> T alignedToBitWidth(T value)`

Aligns `value` to the next value on the stream's current bit width and returns the result. `value` must be [integral](https://en.cppreference.com/cpp/concepts/integral).

### `template <typename T> T* addBasePtr(const T* ptr, const void* base)`

Returns the sum of `ptr + base`.

This is based on Criterion's `RwPtrAddBasePtr<T>(T*, void*)`.

### `template <typename T> T* subtractBasePtr(const T* ptr, const void* base)`

Returns the difference of `ptr - base`.

This is based on Criterion's `RwPtrSubtractBasePtr<T>(T*, void*)`.

### `template <typename Tp, typename Tb> Tp* addBaseOffset(const Tp* ptr, Tb base)`

Returns the sum of `ptr - base`. `base` must be [integral](https://en.cppreference.com/cpp/concepts/integral).

### `template <typename Tp, typename Tb> Tp* subtractBaseOffset(const Tp* ptr, Tb base)`

Returns the difference of `ptr - base`. `base` must be [integral](https://en.cppreference.com/cpp/concepts/integral).
