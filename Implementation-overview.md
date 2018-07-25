In my personal case, the MPR-6ZHMAUT (1 unit for the moment) is used with a USB Sound Card Terratec Aureon 7.1, alsa and 4 mopidy's server unit to act as 4 different input channels (channel 01 to 04 on the amp), and 4 different spotify stream. 

![Overview](http://jaywax.free.fr/wp-content/uploads/domogik-plugin-6zhmaut1.png)

# Alsa
The alsa part is used to initiate 4 independent stereos channels : 

**/etc/asound.conf**
````````
pcm_slave.eightchannels {
       pcm "hw:1,0"
       channels 8
}
pcm.stereo1 {
       type plug
       slave.pcm {
       type dshare
       ipc_key 87882222
       slave eightchannels
       bindings [ 2 3 ]
}
}
pcm.stereo2 {
       type plug
       slave.pcm {
       type dshare
       ipc_key 87882222
       slave eightchannels
       bindings [ 4 5 ]
}
}
pcm.stereo3 {
       type plug
       slave.pcm {
       type dshare
       ipc_key 87882222
       slave eightchannels
       bindings [ 6 7 ]
}
}
pcm.stereo4 {
       type plug
       slave.pcm {
       type dshare
       ipc_key 87882222
       slave eightchannels
       bindings [ 0 1 ]
}
}
````````
# Mopidy
Each mopidy server will bind to a different alsa output (eg stereo1 to stereo4) and listen on a different tcp port (for remote control) :
**/etc/mopidy.conf**
````````
[core]
cache_dir = /var/cache/mopidy
config_dir = /etc/mopidy
data_dir = /var/lib/mopidy

[logging]
config_file = /etc/mopidy/logging.conf
debug_file = /var/log/mopidy/mopidy-debug.log

[local]
enabled = true
media_dir = /mnt/zique
library = json

[m3u]
playlists_dir = /var/lib/mopidy/playlists

[http]
enabled = true
hostname = 10.10.17.2
port = 6680
static_dir =
zeroconf = Mopidy HTTP server on $hostname

[spotify]
username = $your_username
password = $your_password
client_id = $the_client_id
client_secret = $the_client_secret
bitrate = 320

[audio]
output = alsasink device=**stereo1**

[stream]
enabled = true
protocols =
    http
    https
    mms
    rtmp
    rtm
    rtsp
timeout = 5000
metadata_blacklist =

[mopify]
enabled = true
debug = false

````````