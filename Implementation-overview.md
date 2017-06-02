In my personal case, the MPR-6ZHMAUT (1 unit for the moment) is used with a USB Sound Card Terratec Aureon 7.1, alsa and 4 mpd unit to act as 4 different input channels (channel 01 to 04 on the amp) 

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
# Mpd
Each mpd server will bind to a different alsa output (eg stereo1 to stereo4) and listen on a different tcp port (for remote control) :
**/etc/mpd.conf**
````````
# Mpdmusic_directory         "/mnt/zique"
playlist_directory      "/var/lib/mpd/playlists/jay"
db_file                 "/var/lib/mpd/tag_cache"
log_file                "/var/log/mpd/mpd.log"
pid_file                "/run/mpd/pid"
state_file              "/var/lib/mpd/state"
sticker_file            "/var/lib/mpd/sticker.sql"
user                    "mpd"
bind_to_address         "10.10.8.6"
port                    "6601"
input {
                plugin "curl"
}
audio_output {  
                type            "alsa"
                name            "stereo1"       # the important part
                device          "stereo1"       # the important part
}
filesystem_charset              "UTF-8"
id3v1_encoding                  "UTF-8"
volume_normalization            "yes"
````````
Another mpd server for a different output
**/etc/mpd2.conf**
````````
music_directory         "/mnt/zique"
playlist_directory      "/var/lib/mpd/playlists/sof"
database {
    plugin "proxy"
    host "10.10.8.6"
    port "6601"
}
log_file                        "/var/log/mpd/mpd2.log"
pid_file                        "/run/mpd/pid2"
state_file                      "/var/lib/mpd2/state"
sticker_file                   "/var/lib/mpd2/sticker.sql"
user                            "mpd"
bind_to_address         "10.10.8.6"
port                            "6602"
input {
                plugin "curl"
}
audio_output {
                type            "alsa"
                name            "stereo2"
                device          "stereo2"       # optional
}
filesystem_charset              "UTF-8"
id3v1_encoding                  "UTF-8"
volume_normalization            "yes"
````````