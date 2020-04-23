# Arguments
## Available arguments
| Short | Long | Description |
|-|-|-|
| -i | [--input](#input) | Inputs the URL |
| -h | [--help](#help) | Displays help message and exits |
| N/A | [--version](#version) | Displays the version and exits |
| -p | [--password](#password) | Indicates password for website that requires login<sup>[[1]](#Notes)</sup> |
| -u | [--username](#username) | Indicates username for website that requires login<sup>[[1]](#Notes)</sup> |
| -r | [--resolution](#resolution) | Indicates the resolution to look for |
| -l | [--language](#language) | Selects the language for the show |
| -se | [--season](#season) | Indicates what season to download |
| N/A | [--skip](#skip) | Skips video download and downloads subtitles only |
| -nl | [--nologin](#nologin) | Skips login for websites that require login<sup>[[2]](#Notes)</sup> |
| -o | [--output](#output) | Indicates where to store the downloaded videos<sup>[[3]](#Notes)</sup> |
| -n | [--newest](#newest) | Downloads the newest video for the show provided |
| -rn | [--range](#range) | Indicates what episodes to download |
| -v | [--verbose](#verbose) | Important Debugging Flag |
| -x | [--exclude](#exclude) | Indicates what videos should not be downloaded |
| N/A | [--search](#search) | Search for an anime/cartoon url |
| N/A | [--gui](#gui) | Opens the GUI for this script |

## Input
**Usage:** Required argument to tell the script what to download.  
**Example:** `python __main__.py -i https://www.wcostream.com/anime/one-piece-english-subbed-episodes`  
**Example:** `python __main__.py -i "One Piece"`  
This first example is using the link from a website to download the video.  
The second example will reference the `savedURL.json` file to see if the user has either downloaded `"One Piece"` before or if the user manually put it inside that file. If so begin to download that show.

## Help
**Usage:** Displays the help message and exits the script.  
**Example:** `python __main__.py -h`  
**Example:** `python __main__.py --help`  
It does what you think does..

## Version
**Usage:** Displays the version of script the user is running and exits the script.   
**Example:** `python __main__.py --version`  
It does what you think does..

## Password
**Usage:** Indicates password for website that requires login<sup>[[1]](#Notes)</sup>  
**Example:** `python __main__.py -i https://www.crunchyroll.com/one-piece/episode-929-the-bond-between-prisoners-luffy-and-old-man-hyo-794472 -u EpicUsername -p EpicPassword`  
**Example:** `python __main__.py -i https://www.crunchyroll.com/one-piece/episode-929-the-bond-between-prisoners-luffy-and-old-man-hyo-794472 --username EpicUsername --password EpicPassword`  
If either `-u` or `-p` is required, you must provide **BOTH** of the arguments, not just one.

## Username
**Usage:** Indicates username for website that requires login<sup>[[1]](#Notes)</sup>  
**Example:** `python __main__.py -i https://www.crunchyroll.com/one-piece/episode-929-the-bond-between-prisoners-luffy-and-old-man-hyo-794472 -u EpicUsername -p EpicPassword`  
**Example:** `python __main__.py -i https://www.crunchyroll.com/one-piece/episode-929-the-bond-between-prisoners-luffy-and-old-man-hyo-794472 --username EpicUsername --password EpicPassword`  
If either `-u` or `-p` is required, you must provide **BOTH** of the arguments, not just one.

## Resolution
**Usage:** Indicates the resolution to look for  
**Possible Inputs:** 360, 480, 720, 1080  
**Example:** `python __main__.py -i https://www.wcostream.com/one-piece-episode-929-english-subbed -r 480`  
**Example:** `python __main__.py -i https://www.wcostream.com/one-piece-episode-929-english-subbed --resolution 720`  
The first example will attempt to download the video in `480p` quality while the second example will attempt to download the video at `720p` quality

## Language
**WIP** - Will be used for CrunchyRoll only..

## Season
**Usage:** Indicates what season to download  
**Possible Inputs:** Whole numbers _(ie. 1, 2, 3, etc)_  
**Example:** `python __main__.py -i https://www.wcostream.com/anime/one-piece-english-subbed-episodes -se 1`  
**Example:** `python __main__.py -i https://www.wcostream.com/anime/one-piece-english-subbed-episodes --season 2`  
The first example will attempt to download all of Season One of `My Anime` while example two will try to download Season Two.  
This may not work if the show does not contain **season** in the url

## Skip
**WIP** - Will be used for CrunchyRoll only..

## Nologin
**Usage:** Skips login for websites that require login<sup>[[2]](#Notes)</sup>  
**Example:** `python __main__.py -i https://www.crunchyroll.com/one-piece/episode-929-the-bond-between-prisoners-luffy-and-old-man-hyo-794472 -nl -r 480`  
**Example:** `python __main__.py -i https://www.crunchyroll.com/one-piece/episode-929-the-bond-between-prisoners-luffy-and-old-man-hyo-794472 --nologin -r 480`  
Both examples will attempt to download the video at `480p` quality without logging into the website.  
This only allows the user to download `480p` from certain websites! _(ie. CrunchyRoll)_  
If using `-nl, --nologin` the user **MUST** specify `-r 480` or the script will not continue

## Output
**Usage:** Indicates where to store the downloaded videos<sup>[[3]](#Notes)</sup>    
**Example:** `python __main__.py -i https://www.wcostream.com/one-piece-episode-929-english-subbed -o "C:\Users\iEpic\Videos\My Anime"`  
**Example:** `python __main__.py -i https://www.wcostream.com/one-piece-episode-929-english-subbed --output "/home/iEpic/Videos/My Anime"`  
Both examples will attempt to download the video and put it in the specified output location.  
If the specified output location does not exists the script will default to the `Output` folder location

## Newest
**Usage:** Downloads the newest video for the show provided  
**Example:** `python __main__.py -i https://www.wcostream.com/anime/one-piece-english-subbed-episodes -n`  
**Example:** `python __main__.py -i "One Piece" --newest`  
Both examples will attempt to download the newest video from "One Piece"

## Range
**Usage:** Indicates what episodes to download  
**Example:** `python __main__.py -i https://www.wcostream.com/anime/one-piece-english-subbed-episodes -rn 1-10`  
**Example:** `python __main__.py -i "One Piece" --range 1-10`  
Both examples will attempt to download episodes 1-10 in *ALL* seasons of "One Piece"  
To specify episodes 1-10 of a specific season please use [[--season]](#Season)

## Verbose
**Usage:** Important Debugging Flag  
**Example:** `python __main__.py -i https://www.wcostream.com/anime/one-piece-english-subbed-episodes -rn 1-10 -v`  
**Example:** `python __main__.py -i "One Piece" --range 1-10 --verbose`  
Both examples will attempt to download episodes 1-10 in *ALL* seasons of "One Piece" and log all important information to a `.log` file for further investigation if a problem occurs

## Exclude
**Usage:** Important Debugging Flag  
**Example:** `python __main__.py -i https://www.wcostream.com/anime/one-piece-english-subbed-episodes -n -x ova,movie`  
**Example:** `python __main__.py -i "One Piece" -n -x ova,movie`  
Both examples will attempt to download the newest episode of "One Piece" that doesn't contain "OVA" or "Movie" in the title

## Search
**Usage:** Search for an anime/cartoon url  
**Example:** `python __main__.py --search`  
Use only the argument `--search` to access the search function. Follow the steps after running the above example command  
If the user wants to search all anime/cartoon shows that start with a character, use `^`. For example all shows that start with `A`, the user will type `^a`

## GUI
**Usage:** Opens the GUI for this script  
**Example:** `python __main__.py --gui`  
This argument is to provide the user with a GUI for this script.  
The GUI will not be updated with the newest features that come out until tested thoroughly from the Command Line first  
As of, `v2020.04.22.2` it is still in testing!

## Notes
**1** - Some websites require a username and password to download HD (720p or above) quality and you must use both the `-u` and `-p` arguments when it is required. ie CrunchyRoll  
**2** - This can be used to skip logging in on certain websites but will limit the download quality to 480p. ie CrunchyRoll  
**3** - This argument only works if the path already exists. If it does not exist, it will default to the regular `Output` folder