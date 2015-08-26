```
13:51 < punto> CodeEx: you have to add the track like this http://www.godotengine.org/forum/viewtopic.php?f=11&t=2581
13:51 < punto> I mean like this anim.add_track(Animation.TYPE_METHOD)
13:52 < punto> then add the value like this anim.track_insert_key(track_num, time_ofs, { "method": "anim_run_action", "args": [argument1, argument2] } )
```