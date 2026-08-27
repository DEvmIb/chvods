## chvods
- feel free to send me ideas via Matrix: [@b3t4f4c3:matrix.org](https://matrix.to/#/@b3t4f4c3:matrix.org)
- container: https://github.com/users/DEvmIb/packages/container/package/chvods

### container configs
volume: /app
port: 5001

### switches

```
config_keys = {
    "UPDATE_INTERVAL": UPDATE_INTERVAL,
    "PORT": PORT,
    "VOLUME": VOLUME, # persist data path. default: .
    "TR_URL": TR_URL, # set the tr-exp url: e.g: http://127.0.0.1:5000
    "PROXY_META": PROXY_META, # proxy for meta data/manifest
    "PROXY_DATA": PROXY_DATA, # proxy for segments
    "CAT_NEW": CAT_NEW, # cat name for new items
    "CAT_UP": CAT_UP, # cat name for upcomming items
    "CAT_LAST": CAT_LAST, # cat name for last chance
    "CAT_TIME": CAT_TIME, # search between. cat_new, cat_up, cat_last max days. default 60 * 60 * 24 * 7
    "MPD_TIME": MPD_TIME, # mpd cache time. default: 60 * 60 * 12
    "USERS": USERS, # see below
    "USERS_NO_AUTH": USERS_NO_AUTH, # disable auth, set to 1
    "DISABLE_SPORT": DISABLE_SPORT,
    "DISABLE_MOVIES": DISABLE_MOVIES,
    "DISABLE_SERIES": DISABLE_SERIES,
}
```

> switches as env: TR_VOLUME=/data
> using switches on commandline: --volume=/data

### user config:
- ```--users=user1@pass1:user2@pass2:user@pass```
- ```TR_USERS="user1@pass1:user2@pass2:user@pass"```
