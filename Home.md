# AirPlay - The Protocol
> AirPlay is a proprietary protocol stack/suite developed by Apple Inc. that allows wireless streaming between devices of audio, video, device screens, and photos, together with related metadata. Originally implemented only in Apple's software and devices, it was called AirTunes and used for audio only.
>
> -- <cite>Wikipedia</cite>

## Disclaimer
This guide is for educational purposes only.  
You don't need to follow this guide to use airplay with compatible devices.  
This guide is not meant to incite hacking.  

## Knowledge info
| Protocols used | Enc/Dec Algorithm used | Audio and Video foundation used |
|----------------|-----------------|---------------------------------|
| [mDNS](https://tools.ietf.org/html/rfc6762) | [ed25519](https://tools.ietf.org/html/rfc8032) | [H264]() |
| [HTTP]() | [AES CBC](https://tools.ietf.org/html/rfc3602) | [AAC]() |
| [RTP](https://en.wikipedia.org/wiki/Real-time_Transport_Protocol) | [AES CTR](https://tools.ietf.org/html/rfc3686) | [ALAC]() |
| [RTSP](https://it.wikipedia.org/wiki/Real_Time_Streaming_Protocol) | [curve25519](https://en.wikipedia.org/wiki/Curve25519) | [PWM]() |
| [NTP](https://en.wikipedia.org/wiki/Network_Time_Protocol) | - | - |

## Service Discovery

AirPlay can find devices thanks to mDNS protocol.
In a local network, the receiving device advertises two services (AirTunes service and AirPlay service) publishing 'A', 'TXT', 'PTR' and 'SRV' records.  
The caller, on the other hand, sends an IP multicast query message to identify the receiver.  

AirTunes service is used to exchange informations between devices.  
AirPlay service is used to send/receive audio and video streaming.

### How to find services

If we try to sniff the local network traffic with WireShark we can find the DNS records published by the receiver.  
Filter used on WireShark: _ip.src == 192.168.1.197 && mdns_.  

**PTR**: _retrieve info about available receiver's services_  
  
<img width="700" alt="Schermata 2021-03-18 alle 22 31 27" src="https://user-images.githubusercontent.com/11635557/111701791-9a69b900-883b-11eb-9ef7-b7a2fac7bc11.png">
  
**TXT**: _retrieve info about functionality available on receiver (ex: supported encryption types and other similar metadata)_  
  
<img width="700" alt="Schermata 2021-03-18 alle 22 32 21" src="https://user-images.githubusercontent.com/11635557/111702236-3d223780-883c-11eb-869a-7218fc8dfa1b.png">
    
**SRV**: _retrieve info about services ports_  
  
<img width="700" alt="Schermata 2021-03-18 alle 22 32 59" src="https://user-images.githubusercontent.com/11635557/111702274-4a3f2680-883c-11eb-8a14-8afdd5b545e0.png">
  

## Services
### AirTunes - The Handshake

Filter used on WireShark: _(ip.src==CLINET_IP && ip.dst==RECEIVER_IP)_  
When you find the correct request/response, you can click Analyze->Follow->TCP Stream to see the full request/response on WireShark.  
  
These are the time-ordered requests and responses.  
You can also understand this from the CSeq header as it is incremental.  
  
    ------ REQUEST GET /info ------
    
    GET /info RTSP/1.0
    X-Apple-ProtocolVersion: 1
    Content-Length: 70
    Content-Type: application/x-apple-binary-plist
    CSeq: 0
    DACP-ID: 6DF49EFF3D005B18
    Active-Remote: 2578169230
    User-Agent: AirPlay/415.3

    bplist00...Yqualifier..ZtxtAirPlay..................................."
    
    // Request is 'x-apple-binary-plist', after decoding:
    
    <plist version="1.0">
    <dict>
      <key>qualifier</key>
        <array>
          <string>txtAirPlay</string>
        </array>
      </dict>
    </plist>
    
Useful information:  
'x-apple-binary-plist' is a special binary encoded plist (apple's binary property list format).  
To understand how to decode 'x-apple-binary-plist' format, read this amazing article by [Christos Karaiskos](https://medium.com/@karaiskc/understanding-apples-binary-property-list-format-281e6da00dbd).  
  
    ------ RESPONSE GET /info ------

    RTSP/1.0 200 OK
    Content-Length: 1689
    Content-Type: application/x-apple-binary-plist
    Server: AirTunes/377.17.24.6
    CSeq: 0
    
    bplist00.......YaudioType........
    .....$&(*....	.
    
    ...%')+TtypeXdisplaysTuuid_..audioInputFormatsXfeatures[refreshRate.. "..!!._..aa:54:01:af:c3:c1...dUmodel.<VheightZAppleTV2,1]sourceVersion_..keepAliveLowPower.-/123456(9;<.0!!!0.78:!=]widthPhysicalV220.68.......[overscanned[widthPixelsO. .w'...n....R^....R..h?.!....$eT.ZmacAddress...,.....\audioFormatsTname.Rvv.....Z..._..inputLatencyMicros[statusFlagsWAppleTV.. "..!!.Wdefault_.$2e388006-13ba-4041-9a67-25dd4a43d536......._..outputLatencyMicros^audioLatenciesXrotation..\heightPixelsVmaxFPSXdeviceID_..audioOutputFormats_.$e0ff8a27-6738-3d56-8a16-cc53aacee925_..keepAliveSendStatsAsBody^heightPhysical.eUwidthRpiRpk..#..8............R.C...".d...j.N.....g.....W.T...+.
    .:...M...............v.i...v... .....a.m.?.P.....................j...........H.@...............>................
    
    
    // Response is 'x-apple-binary-plist', after decoding:

    <plist version="1.0">
      <dict>
        <key>sdk</key>
          <string>AirPlay;2.1.1-f.1</string>
          <key>sourceVersion</key>
          <string>377.17.24.6</string>
          <key>statusFlags</key>
          <integer>580</integer>
          <key>pi</key>
          <string>2A:1B:57:36:38:D4</string>
          <key>name</key>
          <string>Samsung 7 Series (43)</string>
          <key>build</key>
          <string>17.24.6</string>
          <key>model</key>
          <string>UNU7400</string>
          <key>txtAirPlay</key>
          <string>BWFjbD0wGmRldmljZWlkPTcwOjJBOkQ1OjI0OkIyOjkzG2ZlYXR1cmVzPTB4N0Y4QUQwLDB4MzhCQ0I0Ngdyc2Y9MHgzCmZ2PXAyMC4wLjELZmxhZ3M9MHgyNDQNbW9kZWw9VU5VNzQwMBRtYW51ZmFjdHVyZXI9U2Ftc3VuZxxzZXJpYWxOdW1iZXI9MEJQWDNTSUs5MDQ5MjBODXByb3RvdmVycz0xLjETc3JjdmVycz0zNzcuMTcuMjQuNhRwaT0yQToxQjo1NzozNjozODpENChwc2k9MDAwMDAwMDAtMDAwMC0wMDAwLTAwMDAtMkExQjU3MzYzOEQ0KGdpZD0wMDAwMDAwMC0wMDAwLTAwMDAtMDAwMC0yQTFCNTczNjM4RDQGZ2NnbD0wQ3BrPWIyYmI2YzAyOGM4MjgxOTczMDU2YzYyYzNmMzk4NmFhODVjNjhhOWJhZjgzYzBiYjViMzA1NzA4NWI2MzdiZjc=</string>
        <key>PTPInfo</key>
        <string>OpenAVNU ArtAndLogic-aPTP-changes Commit: 17f0335 on Sep 22, 2018</string>
        <key>protocolVersion</key>
        <string>1.1</string>
        <key>audioLatencies</key>
        <array>
          <dict>
            <key>inputLatencyMicros</key>
            <integer>0</integer>
            <key>type</key>
            <integer>100</integer>
            <key>outputLatencyMicros</key>
            <integer>0</integer>
          </dict>
          <dict>
            <key>inputLatencyMicros</key>
            <integer>0</integer>
            <key>audioType</key>
            <string>default</string>
            <key>type</key>
            <integer>100</integer>
            <key>outputLatencyMicros</key>
            <integer>0</integer>
          </dict>
          <dict>
            <key>inputLatencyMicros</key>
            <integer>0</integer>
            <key>audioType</key>
            <string>media</string>
            <key>type</key>
            <integer>100</integer>
            <key>outputLatencyMicros</key>
            <integer>0</integer>
          </dict>
          <dict>
            <key>inputLatencyMicros</key>
            <integer>0</integer>
            <key>audioType</key>
            <string>telephony</string>
            <key>type</key>
            <integer>100</integer>
            <key>outputLatencyMicros</key>
            <integer>0</integer>
          </dict>
          <dict>
            <key>inputLatencyMicros</key>
            <integer>0</integer>
            <key>audioType</key>
            <string>speechRecognition</string>
            <key>type</key>
            <integer>100</integer>
            <key>outputLatencyMicros</key>
            <integer>0</integer>
          </dict>
          <dict>
            <key>inputLatencyMicros</key>
            <integer>0</integer>
            <key>audioType</key>
            <string>alerts</string>
            <key>type</key>
            <integer>100</integer>
            <key>outputLatencyMicros</key>
            <integer>0</integer>
          </dict>
        </array>
        <key>pk</key>
        <data>
          sHcn1vbNbgi1jt5SXsPN6qJSrZ9oP+shLviiBSRlVOc=
        </data>
        <key>features</key>
        <integer>255521305393072848</integer>
        <key>displays</key>
        <array>
          <dict>
            <key>height</key>
            <integer>1080</integer>
            <key>width</key>
            <integer>1920</integer>
            <key>rotation</key>
            <false/>
            <key>widthPhysical</key>
            <false/>
            <key>heightPhysical</key>
            <false/>
            <key>widthPixels</key>
            <integer>1920</integer>
            <key>heightPixels</key>
            <integer>1080</integer>
            <key>refreshRate</key>
            <integer>60</integer>
            <key>features</key>
            <integer>14</integer>
            <key>maxFPS</key>
            <integer>30</integer>
            <key>overscanned</key>
            <false/>
            <key>uuid</key>
            <string>e0ff8a27-6738-3d56-8a16-cc53aacee925</string>
          </dict>
        </array>
      </dict>
    </plist>


WARN: This response was sniffed by WireShark from my Smart TV (Samsung 7 Series 43) and not from an AppleTV.

	POST /pair-setup RTSP/1.0
	Content-Length: 32
	Content-Type: application/octet-stream
	CSeq: 1
	DACP-ID: 6DF49EFF3D005B18
	Active-Remote: 2578169230
	User-Agent: AirPlay/371.4.7

	...............f.......|..1...Rt
  
Client (iOS Device) send this request to ask for our Ed25519 public key.
It send a body of 32 bytes, we must return 32 bytes (our Ed25519 public key).

**How it work?**  
IDK. But you can ignore the request body and return the key.

I have found this on internet:

> Before AppleTV return 32 bytes value to the client, call 'FdkDecodeAudioFun8(rawData, 32, jg, out_size, 1, sessionId);' method.  
> * rawData: request body  
> * 32: body length  
> * jg: ???  
> * out_size: response length  
> * sessionId: id used to know current context (AppleTV supporting up to 16 sessions)  
>  
> Someone has found that method on 'libhpplayaudio.so' library.  
> After some analysis they came up with this diagram:  
>  
> ![2ab98ede70f02263e0ec17115ae7486b](https://user-images.githubusercontent.com/11635557/111709350-bbd0a200-8847-11eb-92cd-93d4b916d366.jpeg)  
> 
> -- <cite>https://www.itread01.com/hkeyxif.html</cite>

