### Sender
```java
Mickde-MacBook-Pro:SoundDrop micklin$ ./send_ip micklin goodstuff
209.2.212.160
INFO: Initializing SoundDrop...
INFO: Building transmission...
201 *
185 186 *
187 *
185 189 191 192 194 *
187 189 191 192 198 200 *
188 *
185 187 188 190 191 193 196 198 199 *
185 186 190 191 193 194 196 198 199 *
187 188 190 191 193 196 198 199 *
186 187 188 190 191 *
186 188 *
185 186 187 190 191 193 194 195 196 198 199 *
185 186 187 188 190 191 195 198 199 *
185 186 189 190 191 195 197 198 199 *
185 187 189 190 191 194 195 198 199 *
186 187 190 191 *
202 *
INFO: Sending transmission...
2017-04-23 14:03:21.405 send_ip[35099:39964511] 14:03:21.404 WARNING:  140: This application, or a library it uses, is using the deprecated Carbon Component Manager for hosting Audio Units. Support for this will be removed in a future release. Also, this makes the host incompatible with version 3 audio units. Please transition to the API's in AudioComponent.h.
INFO: Done! Exiting...
```


### Receiver
```java
Mickde-MacBook-Pro:SoundDrop micklin$ ./sound
patest_record.c modify make Example
2017-04-23 14:03:20.128 sound[35098:39964501] 14:03:20.128 WARNING:  140: This application, or a library it uses, is using the deprecated Carbon Component Manager for hosting Audio Units. Support for this will be removed in a future release. Also, this makes the host incompatible with version 3 audio units. Please transition to the API's in AudioComponent.h.

=== Now recording!! Please speak into the microphone. ===
index = 43520
index = 88064
index = 132096
index = 176128
index = 220160
index = 220500
sample max amplitude = 24797
sample average = 874.670465
Wrote data to 'recorded.wav'
@ time 1.33515s
Tracked freq (100 Hz): 201 
@ time 1.43515s
Tracked freq (100 Hz): 185 186 
Ready to read pkts:3
@ time 1.53515s
Tracked freq (100 Hz): 187 
Ready to read data len :4
@ time 1.63515s
Tracked freq (100 Hz): 185 189 191 192 194 
@ time 1.73515s
Tracked freq (100 Hz): 187 189 191 192 198 200 
@ time 1.83515s
Tracked freq (100 Hz): 188 
Ready to read data len :8
@ time 1.93515s
Tracked freq (100 Hz): 185 187 188 190 191 193 196 198 199 
@ time 2.03515s
Tracked freq (100 Hz): 185 186 190 191 193 194 196 198 199 
@ time 2.13515s
Tracked freq (100 Hz): 187 188 190 191 193 196 198 199 
@ time 2.23515s
Tracked freq (100 Hz): 186 187 188 190 191 
@ time 2.33515s
Tracked freq (100 Hz): 186 188 
Ready to read data len :10
@ time 2.43515s
Tracked freq (100 Hz): 185 186 187 190 191 193 194 195 196 198 199 
@ time 2.53515s
Tracked freq (100 Hz): 185 186 187 188 190 191 195 198 199 
@ time 2.63515s
Tracked freq (100 Hz): 185 186 189 190 191 195 197 198 199 
@ time 2.73515s
Tracked freq (100 Hz): 185 187 189 190 191 194 195 198 199 
@ time 2.83515s
Tracked freq (100 Hz): 186 187 190 191 
ascii codes
109 105 99 107 108 105 110 0 
103 111 111 100 115 116 117 102 102 0 
209.2.212.160
micklin
goodstuff
```

[src](https://github.com/Sound-drop/SoundDrop/commit/9c985d20a974b18a407b01a63905c14130fbd90f)
