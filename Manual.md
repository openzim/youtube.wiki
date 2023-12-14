Youtube scraper is creating a ZIM from:
- one Youtube **channel**
- one Youtube **user**
- one or multiple Youtube **playlist(s)**

The ZIM will contain the selected set of videos. 

Since videos are consuming a lot of disk storage, it is wise to avoid creating a ZIM with too many videos which would be too big for ZIM end-users. This is typically a situation encountered when creating a ZIM from a proficient Youtube user or channel. It is preferable to split the Youtube user or channel content into multiple ZIMs, based on playlists which are usually available on proficient user or channel. Unfortunately, not all user or channel are providing playlists, or sometimes these playlists are incomplete or not up to date. 

When archiving a user or channel, it is hence **very important** to decide if you create a single ZIM or if you create one ZIM per playlist of the Youtube user or channel.

To help automating the creation of one ZIM per user or channel playlist, the scraper has two main types of operation, controlled by the `Playlists mode` flag:
- single mode, where all videos of a **single** user / channel / playlist are archived into a single ZIM
- playlists mode, where **all** playlists of a **single** user / channel are archived into multiple ZIMs
  - for instance, if you are archiving a user with 10 playlists, you will get 10 ZIMs, one per playlist
  - if the user / channel creates a new playlist, the corresponding ZIM will automatically be created at next scraper execution
  - moreover, with this mode you have only one Zimfarm recipe to maintain, all ZIMs are updated at the same time, and you avoid to overwhelm Zimfarm workers with too many tasks for a single user / channel ; but you cannot request update of a single ZIM, all of them will be updated at the same time

Note that in any case, the scraper is not (yet?) capable to create multiple ZIMs based on playlists created and maintained by Zimfarm editors. The playlist has to be created and maintained by the Youtube user / channel.

## Scraper flags

In addition to descriptions already presented in the Zimfarm UI, you will find below some explanations about each flag.

Usage column explains if the flag should be set only in Single mode, only in Playlists mode, or for both modes.

| Flag name | Usage | Comments |
|----|----|----|
| `Optimization Cache URL` | Both | This is very important, please ensure that proper bucket is used to not mess with data storage |
| `API Key` | Both | This is the technical identifier used to query Youtube API. To be created by QQQ. Very important as well to use proper value here to not mess with other recipes |
| `Playlists mode` | Both | To select normal mode, the `Playlists mode` flag must be `Not set`. In this mode, you will create one ZIM with all videos of a given Youtube user, channel or playlist. <br/> To select the playlists mode, the `Playlists mode` flag must be `Enabled`. In this mode, you will create one ZIM per playlist of a given Youtube user or channel. |
| `Youtube ID(s)` | Both | If `Type` is set to `user` or `channel`, this flag holds a single ID of the user or channel. It could be either the displayed name (e.g. `Madrasa` without any leading `@`) or the technical ID. <br/> If `Type` is set to `playlist`, this flag may contains the ID of multiple playlists, separated by a comma. All videos of all selected playlists will be archived in a single ZIM file |
| `Type` | Both | In `Playlists mode`, the value must be either user or channel |
| `Language` | Both | |
| `ZIM Name` | Single | Do not use in `Playlists mode`, use `Playlists Name`. |
| `ZIM Filename` | Single | Do not use in `Playlists mode`, use `Playlists ZIM filename`. <br/> Not mandatory, if not provided it will be automatically computed based on the `ZIM Name`. If set, this parameter **must** include the {period} placeholder which will be replaced by the current period at ZIM creation (e.g. `super_zim_eng_all_{period}.zim`).
| `Title` | Single | Do not use in `Playlists mode`, use `Playlists title`|
| `Description` | Single | Do not use in `Playlists mode`, use `Playlists description` | 
| `Playlists Name` | Playlists |  Do not use in `Single mode`, use `ZIM Name`. <br/> Format use to build ZIM Name for each playlist / ZIM. <br/>It can be a static value like "Super Name" (meaning all ZIMs will share the same name, not recommended. <br/>It should use placeholders like "{creator_name} - {title}". For each ZIM, the placeholders will be replaced by their respective values for the current playlist.<br>E.g. if value is "{creator_name} - {title}", and the playlist has a title "Super playlist 1" and the creator name is "Bob", then the ZIM name will be "Super playlist 1 - Bob".<br/>You can use any combination of placeholders and raw text. |
| `Playlists ZIM Filename` | Playlists | Do not use in `Single mode`, use `ZIM filename`. Not mandatory, if not provided it will be automatically computed based on the `Playlists Name` parameter. |
| `Playlists title` | Playlists | Do not use in `Single mode`, use `Title` |
| `Playlists description` | Playlists | Do not use in `Single mode`, use `Description` |
| `Content Creator` | Both | |
| `ZIM Tags` | Both | |
| `Locale` | Both | |
| `Only after date` | Both | Note that in addition to the simple YYYYMMDD format (e.g. 20230612 for 12th June 2023), it also support relative dates with the `(now\|today)[+-][0-9](day\|week\|month\|year)(s)` format. For instance, if you want to archive all videos published after two months ago, you use "now-2months" and the date limit will be updated at each recipe execution |
| `Video format` | Both | |
| `Low Quality` | Both | |
| `Use any optimized version` | Both | Every video processed by the scraper is re-encoded to limit its size and stored in what is called a Zimfarm cache (identified by the `Optimization cache URL`). To avoid re-encoding the same video multiple times across multiple executions, the scrapper first check for the presence of each video in the cache. If the video is present in the cache, this is directly archived in the ZIM to save bandwidth and computing time. However, some videos might change only due to a very small edit, creating a new video version in Youtube. By default, the scraper will detect this, not use the obsolete cached version, download this new version and re-encode it. To avoid this (e.g. when a user / channel has many videos or is known to made too many subtle version updates), you can set this flag to `Enabled`. |
| `All Subtitles` | Both | By default, the scraper only includes manually edited Youtube subtitles in the ZIM. If you set this flag to `Enabled`, automatically generated Youtube subtitles are also included in the ZIM. Beware that automated subtitles quality is known to be limited in quality. |
| `Pagination` | Both | How many videos to display per page in the ZIM UI |
| `Auto-play` | Both | Does the video starts automatically when opening it in the ZIM UI |
| `Profile Image` | Both | Customize the profile image used in the ZIM UI |
| `Banner Image` | Both | Customize the banner image used in the ZIM UI |
| `Main Color` | Both | Customize the main color used in the ZIM UI |
| `Secondary Color` | Both | Customize the secondary color used in the ZIM UI |
| `Debug` | Both | |
| `Metadata JSON` | Both | Expert option, used by developers when custom need arises. |
| `Concurrency` | Both | Default value is 1 and it is not recommended to modify this value without developer approval |
| `Output folder` | Both | Technical flag, do not modify, its value must be /output |
| `Temp folder` | Both | Technical flag, do not modify, its value must be /output |