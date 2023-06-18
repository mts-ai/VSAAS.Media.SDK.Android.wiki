### Overview ###

This is an example of a **possible** workflow when adding audio backward channel support to a camera with a speaker
to your Java or Kotlin application.
RTMP(S) is used as the data transfer protocol

**To get the URL to which we will send our audio data, you need to use the getBackwardAudioUrl method on
CloudPlayerSDK object or a ready-made RTMP(S) URL obtained through the corresponding APIs: /cameras/{CAMID}/live_urls/**

### Required ###
1. You must have CloudSDK imported and everything related to it
2. The camera must support backward audio channel (**NELLY** type), which can be found through the 
   corresponding API: /cameras/{CAMID}/audio/
```Java
    {
        "caps": {
            ...
            "backward_formats": [
            ...
            "NELLY",
            ...
            ],
            ...
        },
        ...
    }
```

## Set up dependencies ##
1. Add CloudSDK (which includes EncoderSDK) to your project
```Java
    implementation "com.vxg.cloudsdk:cloudsdk:2.0.314"
```

2. Add the necessary permissions to use the microphone and the Internet
```Java
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.INTERNET" />
```

## Implementation ##
1. Add MediaCapture and MediaCaptureConfig objects
```Java
    import veg.mediacapture.sdk.MediaCapture;
    import veg.mediacapture.sdk.MediaCaptureCallback;
    import veg.mediacapture.sdk.MediaCaptureConfig;

    private MediaCapture mediaCapture;
    private MediaCaptureConfig mediaCaptureConfig;
```

2. Configure your MediaCapture object to work with the camera's audio backward channel and open it
```Java    
    // Backward Audio Capture
    mediaCapture = new MediaCapture(this, null, false);

    mediaCaptureConfig = mediaCapture.getConfig();

    mediaCaptureConfig.setCaptureMode(MediaCaptureConfig.CaptureModes.PP_MODE_AUDIO.val());
    mediaCaptureConfig.setAudioChannels(1);
    mediaCaptureConfig.setAudioFormat(MediaCaptureConfig.TYPE_AUDIO_G711_ALAW);
    mediaCaptureConfig.setAudioSamplingRate(8000);
    mediaCaptureConfig.setStreamType(MediaCaptureConfig.StreamerTypes.STREAM_TYPE_RTMP_PUBLISH.val());
    mediaCaptureConfig.setStreaming(true);

    mediaCaptureConfig.setUrl(MediaCaptureConfig.StreamerTypes.STREAM_TYPE_RTMP_PUBLISH.val(), rtmpUrl);

    // change audio input
    AudioManager audio_manager = (AudioManager) getApplicationContext().getSystemService(Context.AUDIO_SERVICE);
    audio_manager.setMode(AudioManager.MODE_IN_COMMUNICATION);
    audio_manager.setSpeakerphoneOn(true);

    mediaCaptureConfig.setAudioSource(MediaRecorder.AudioSource.MIC);

    // rtmp publish url
    mediaCaptureConfig.setUrl(rtmpUrl);

    mediaCapture.Open(mediaCaptureConfig, new MediaCaptureCallback() {
        @Override
        public int OnCaptureStatus(int arg) {
            MediaCapture.CaptureNotifyCodes status = MediaCapture.CaptureNotifyCodes.forValue(arg);
            // handle, if need
            return 0;
        }

        @Override
        public int OnCaptureReceiveData(ByteBuffer buffer, int type, int size, long pts) {
            Log.d(TAG, "OnCaptureReceiveData: type: " + type + ", size: " + size + ", pts: " + pts);
            return 0;
        }
    });
```

4. Getting started audio backward channel and audio data transmission
```Java    
    mediaCapture.StartStreaming();
```

5. Stopping the audio backward channel and audio data transmission
```Java    
    mediaCapture.StopStreaming();
```

8. Closing an object
```Java    
    mediaCapture.close()
```    

