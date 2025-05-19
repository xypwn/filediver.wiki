Audio files and the relationships between different file types can be a bit counterintuitive, so this page attempts to explain them.

[Wwise](https://en.wikipedia.org/wiki/Audiokinetic_Wwise) is the audio engine used by HD2. Therefore, all audio files have a type called something with "wwise".

## `wwise_bank` (a.k.a. audio bank)
- This is where you'll want to pull most audio content from, as all used audio banks have a known file name
- Audio banks contain multiple audio streams. Each stream has a unique ID within the audio bank
- Audio banks are named `content/audio/[...]` or `content/audio/<language>/[...]` for language-specific audio
- The same language-specific audio in a different language will have the same ID (e.g. 5940601 in `content/audio/us/helldiver_purist_VO` (American English) is equivalent to 5940601 in `content/audio/de/helldiver_purist_VO` (German))
- Filediver (GUI) can preview and export audio banks without the need for any additional software

## `wwise_stream`
- You usually don't want to deal with these files! Almost all `wwise_stream` files are referenced in a `wwise_bank`, where they are much easier to identify.
- This is where most of the audio stream data is contained

## Other wwise formats
- `wwise_dep` contains the unhashed name of the `wwise_stream` of the same name.
- I don't know enough about `wwise_metadata` and `wwise_properties` to share anything useful here.