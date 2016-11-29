# Bar file format (.bars)

The *.bars* file format stores a contiguous series of bars in a time consecutive order without gaps. The file format and serialization are custom binary implementations geared towards ultra high performance *(see performance section)*.

The file format is designed such that retrieving a subset of the series will be as fast and lightweight as possible. In essence, if you know the starting and ending time of the series and the physical size of the individual bars on disk, you can pinpoint any subset of bars with O(1) complexity, no querying or searching has to be performed and no traditional data indexing is required for this to work.

Once you have pinpointed the subset of the file needed, it is simply a matter of streaming and deserializing the data in order to get it into application scope.

> It is important to understand that since gaps in the data are stored, the format sacrifices storage space in return for processing simplicity *and therefore speed*.

## The physical format

A *.bars* file consists of a **header** *(describing the series)* and a **body** *(containing the actual bar data)*.

```
-----------------------------------------------------------------
|   header   | b1 | b2 | b3 | b4 | b5 | b6 | b7 | b8 | b9 | .....
-----------------------------------------------------------------
|     120    |  n |  n |  n |  n |  n |  n |  n |  n |  n | .....
-----------------------------------------------------------------
```
*Where __n__ is the size of individual bars*

### Header

The header describes the series and is **120 bytes** long.

- **Name**: `100 bytes`
  - An application specific series name
  - Any ascii `string`
- **From**: `8 bytes`
  - The starting date and time of the series
  - Specified in `System.DateTime.Ticks`
- **Tick**: `8 bytes`
  - The tick frequency of the series
  - Specified in `milliseconds`
- **Size**: `4 bytes`
  - The physical size of each bar
  - Specified in `bytes`

### Body

The body contains the actual raw bar data and is **variable size**.

Notes:
- There are no separators between bar entries
- If a bar is missing, an entry still exists but is essentially unallocated
- Bars are not expected to carry timestamps, this is calculated from the series itself

> Even though the body is variable size, it is directly proportional to the number of bars being stored.

## Example

Given a series on disk:

- `From`: 01/01/2016 00:00:00
- `Tick`: 3600000 *(1 hour)*
- `Size`: 40 *(bytes)*

Given a request:

- `From`: 01/01/2016 07:00:00
- `To`: 01/01/2016 13:00:00

Directly streams **6 bars** from bytes 400 to 640

- To calculate `starting index`
  - series.header.length + (((request.from - series.from).milliseconds / series.tick) * series.size)
  - 120 + ((25200000 / 3600000) * 40)
  - 120 + (7 * 40)
  - **400**
- To calculate `ending index`
  - starting index + (((request.to - request.from).milliseconds / series.tick) * series.size)
  - 400 + ((21600000 / 3600000) * 40)
  - 400 + (6 * 40)
  - **640**

## Performance

Since the design of the format allows us to effectively stream bars directly from disk, the performance of the library should be on par with the IO performance of the machine it is running on (dependant on the overhead of how we read from file and deserialize the data)...

#### Sample performance

The project is just getting traction and it is still early days so we have done no production quality performance analysis, however initial prototypical tests give us the following numbers (please take them with a pinch of salt):

Reading **32,000,000** bars from a **single 1.4GB .bars** file using a single thread...

- HDD:
  - 8,900 ms (uncached)
    - 3.59 million bars per second
    - 157 MB per second
  - 2,400 ms (cached by os)
    - 13.33 million bars per second
    - 583 MB per second
- SSD:
  - 4,800 ms (uncached)
    - 6.66 million bars per second
    - 292 MB per second
  - 2,200 ms (cached by os)
    - **14.55** million bars per second
    - **636 MB** per second

*Memory mapped performance (once implemented) should be on par with the cached numbers described above*

> `Cached` and `uncached` refer to the Windows cache (files get cached after first read)