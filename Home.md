Welcome to the Seamonkey420s-PlexMetaManager-Config wiki!

Here are some basic ssh/putty commands that are useful when dealing with pmm:


Notes about commands: config-4k.yml located in same folder as main config.yml.  These are using develop docker image (remove :develop if you are using latest or normal pmm docker image)

## ##### Custom Running of Configs from Putty #####
docker run --rm -it -v "/volume1/docker/pmm:/config:rw" meisnate12/plex-meta-manager:develop --config "/config/config-4k.yml" --run


## ##### Synology Task Run Command (just remove -it flags! run as root) #####
docker run --rm -v "/volume1/docker/pmm:/config:rw" meisnate12/plex-meta-manager:develop --config "/config/config-4k.yml" --run

## # ##### Docker Commands in Docker Terminal/Console #####
--run in docker terminal/console--

python plex_meta_manager.py -r

python plex_meta_manager.py --config /config/config-4k.yml
