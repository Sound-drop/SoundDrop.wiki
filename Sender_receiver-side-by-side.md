### Sender
```java
micklin$./send_ip micklin test.txt 
192.168.1.120
INFO: Initializing SoundDrop...
INFO: Building transmission...
201 *
185 186 *
187 *
191 192 196 198 200 *
185 196 197 198 199 *
188 *
185 187 188 190 191 193 196 198 199 *
185 186 190 191 193 194 196 198 199 *
187 188 190 191 193 196 198 199 *
186 187 188 190 191 *
185 188 *
187 189 190 191 193 195 198 199 *
185 186 189 190 191 195 197 198 199 *
186 187 188 190 195 197 198 199 *
188 189 190 191 195 197 198 199 *
*
202 *
INFO: Sending transmission...
2017-04-22 22:13:02.986 send_ip[77805:39077585] 22:13:02.985 WARNING:  140: This application, or a library it uses, is using the deprecated Carbon Component Manager for hosting Audio Units. Support for this will be removed in a future release. Also, this makes the host incompatible with version 3 audio units. Please transition to the API's in AudioComponent.h.
INFO: Done! Exiting...

```

### Receiver
```java
micklin$ ./sound
patest_record.c modify make Example
2017-04-22 22:13:01.089 sound[77804:39077570] 22:13:01.089 WARNING:  140: This application, or a library it uses, is using the deprecated Carbon Component Manager for hosting Audio Units. Support for this will be removed in a future release. Also, this makes the host incompatible with version 3 audio units. Please transition to the API's in AudioComponent.h.

=== Now recording!! Please speak into the microphone. ===
index = 44032
index = 88064
index = 132096
index = 176640
index = 220500
sample max amplitude = 29711
sample average = 1478.828082
Wrote data to 'recorded.wav'
@ time 1.95048s
Tracked freq (100 Hz): 201 
@ time 2.05048s
Tracked freq (100 Hz): 185 186 
Ready to read pkts:3
@ time 2.15048s
Tracked freq (100 Hz): 187 
Ready to read data len :4
@ time 2.25048s
Tracked freq (100 Hz): 190 192 196 198 200 
@ time 2.35048s
Tracked freq (100 Hz): 185 196 197 198 199 
@ time 2.45048s
Tracked freq (100 Hz): 188 
Ready to read data len :8
@ time 2.55048s
Tracked freq (100 Hz): 185 187 188 190 191 193 196 198 199 
@ time 2.65048s
Tracked freq (100 Hz): 185 186 190 191 193 194 196 198 199 
@ time 2.75048s
Tracked freq (100 Hz): 187 188 190 191 193 196 198 199 
@ time 2.85048s
Tracked freq (100 Hz): 186 187 188 190 191 
@ time 2.95048s
Tracked freq (100 Hz): 185 188 
Ready to read data len :9
@ time 3.05048s
Tracked freq (100 Hz): 187 189 190 191 193 195 198 199 
@ time 3.15048s
Tracked freq (100 Hz): 185 186 189 190 191 195 197 198 199 
@ time 3.25048s
Tracked freq (100 Hz): 186 187 188 190 195 197 198 199 
@ time 3.35048s
Tracked freq (100 Hz): 187 189 190 191 195 197 198 199 
@ time 3.45048s
Tracked freq (100 Hz): 
ascii codes
109 105 99 107 108 105 110 0 
116 101 115 116 46 116 116 116 0 
160.168.1.120
micklin
test.ttt

```