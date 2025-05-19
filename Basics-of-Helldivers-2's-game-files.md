In order to understand how to work with the game files, it's important to understand how HD2's files are organized. This page attempts to give an overview.

The terms I am using here tend to be very ambiguous. I'll try to make it as clear as possible which definition I'm referring to in each instance.

## Location
All resource files are stored in `<steam path>/steamapps/common/Helldivers 2/data` (the data folder). Filediver will automatically detect this directory.

## Organization of the data folder
- Files are in groups of up to three, each member having the same hashed file name and a different extension (options are: no extension a.k.a. "main", `.stream` and `.gpu_resources`). These groups are usually called **archives** or **triads** by the community.
- The `game` folder contains encrypted attribute files, which are currently only relevant for armor sets and won't be discussed here.

## Archives
Each archive is a container for multiple **game files**. These contained game files can only be accessed using software like Filediver, Hellextractor, Diver etc.

### Game files (meaning files contained in archives)
#### File names
Each game file has a [hashed](https://en.wikipedia.org/wiki/Hash_function) name and type. This roughly means that we don't know the actual file name, but we can guess a file name and verify if it's correct. Roughly 63% of file names have been cracked as of writing. All file type names have been cracked.

#### File sections (main/stream/gpu_resources)
Each game file can be composed of different sections:
- **main:** metadata or anything not belonging in stream or gpu_resources
- **stream:** streamable CPU resources (e.g. audio data)
- **gpu_resources:** streamable GPU resources (e.g. 3D mesh geometry data)

This is also why you'll see up to three different output files for each game file when extracting as "source" (=raw) in Filediver.