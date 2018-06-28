# Using lsitcm as a CLI

### Prerequisites

- Install lsitcm as a cli.
  - `sudo npm i -g lsitcm`

### Guides

Any arguments given below can be chained together in any order, except for: name, artist, album, which should always be put together, or version, help, skip, previous, which can't be put with any other arguments.

<hr/>

Display the status of playing music.
- `lsitcm`

<hr/>

Display your version of lsitcm.
- `lsitcm -V` or
- `lsitcm --version`

<hr/>

Run any command without any output
- `lsitcm -S [OTHER ARGS]` or
- `lsitcm --silent [OTHER ARGS]`

<hr/>

Display output without color [as of 1.1.0]
- `lsitcm -C` or
- `lsitcm -nocolor`

<hr/>

Toggle pausing
- `lsitcm -P` or
- `lsitcm --playpause`

<hr/>

Skip the current song
- `lsitcm -N` or
- `lsitcm --skip`

<hr/>

Play the previous song
- `lsitcm -R` or
- `lsitcm --previous`

<hr/>

Play a specific song
- `lsitcm -s "[SONG NAME]" -a "[SONG ARTIST]" -l "[SONG ALBUM]"`
###### Note: You can interchangeably use the three fields above to play the first song with the details given

<hr/>

Display a summary of all the arguments
- `lsitcm -h` or
- `lsitcm --help`