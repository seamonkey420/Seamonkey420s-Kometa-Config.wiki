## Welcome to the Seamonkey420s-Kometa-Config wiki!

Here are some basic ssh/putty commands that are useful when dealing with pmm.

_**Notes about commands: **_
* replace config-4k.yml with your .yml filename
* replace /volume1/docker/pmm with your pmm folder path
* if are using develop docker image, add :develop to meisnate12/plex-meta-manager (ie meisnate12/plex-meta-manager:develop)

### Custom Running of Configs from Putty
```
docker run --rm -it -v "/volume1/docker/pmm:/config:rw" meisnate12/plex-meta-manager --config "/config/config-4k.yml" --run
```

### Synology Task Run Command (just remove -it flags! run as root)
```
docker run --rm -v "/volume1/docker/pmm:/config:rw" meisnate12/plex-meta-manager --config "/config/config-4k.yml" --run
```

### Command to run in Docker Terminal/Console
--call default config.yml
```
python plex_meta_manager.py -r
```
--custom yml
```
python plex_meta_manager.py --config /config/config-4k.yml
```
### OUTDATED: PMM Cleanup Commands (does require pmm-cleanup docker image/container to be setup)
--report files:
```
docker run  --rm -v "/volume1/docker/pmm-cleanup:/config:rw" -v "/volume1/PlexMediaServer/AppData/Plex Media Server:/plex:rw" meisnate12/plex-image-cleanup -m report
```
--remove files:
```
docker run --rm -v "/volume1/docker/pmm-cleanup:/config:rw" -v "/volume1/PlexMediaServer/AppData/Plex Media Server:/plex:rw" meisnate12/plex-image-cleanup -m remove
```