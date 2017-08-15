Welcome to the pxScreenLiveStreaming wiki!
# 开发中遇到的问题及解决方案
## waveInStart采集PCM的处理逻辑
### 问题描述

采用waveInStart来采集麦克风的声音。
音频参数:
```        
        WAVEFORMATEX g_sWaveFormat;
        ...
        g_sWaveFormat.wFormatTag      = WAVE_FORMAT_PCM;  
	g_sWaveFormat.nChannels       = 1;  
	g_sWaveFormat.wBitsPerSample  = 16;  
	g_sWaveFormat.nSamplesPerSec  = 8000L;  
	g_sWaveFormat.nBlockAlign     = 2; 
	g_sWaveFormat.nAvgBytesPerSec = 16000L;  
	g_sWaveFormat.cbSize          = 0;
```
目前是每隔1秒钟采集一次，将采集的数据保存在一个buffer中，但是每次采集的数据的长度又可能是不一样的:
```
wHdr1.dwBytesRecorded: 15930
wHdr1.dwBytesRecorded: 15928
wHdr1.dwBytesRecorded: 15928
wHdr1.dwBytesRecorded: 15930
wHdr1.dwBytesRecorded: 15928
...
```
有时可能一样:
```
        WAVEFORMATEX g_sWaveFormat;
        ...
        g_sWaveFormat.wFormatTag      = WAVE_FORMAT_PCM;  
	g_sWaveFormat.nChannels       = 1;  
	g_sWaveFormat.wBitsPerSample  = 16;  
	g_sWaveFormat.nSamplesPerSec  = 44100L;
	g_sWaveFormat.nBlockAlign     = g_sWaveFormat.nChannels * g_sWaveFormat.wBitsPerSample / 8; 
	g_sWaveFormat.nAvgBytesPerSec = 88200;  
	g_sWaveFormat.cbSize          = 0;
```
每秒获取的数据大小:
```
wHdr1.dwBytesRecorded: 87808 Bytes
wHdr1.dwBytesRecorded: 87808 Bytes
wHdr1.dwBytesRecorded: 87808 Bytes
wHdr1.dwBytesRecorded: 87808 Bytes
wHdr1.dwBytesRecorded: 87808 Bytes
wHdr1.dwBytesRecorded: 87808 Bytes
wHdr1.dwBytesRecorded: 87808 Bytes
wHdr1.dwBytesRecorded: 87808 Bytes
```

而**音频编码时，每次取的数据是固定的**。
比如每次2048(ffmpeg编码时通过avcodec_fill_audio_frame可获取该值)
那逻辑上应该怎么处理呢

### 方案分析
方案1: 将采集到的数据放在一个环形buffer中，依次取出来处理。
方案2: 用一个大的buffer，采集到数据后，放在该buffer的尾部，处理时从头部取数据。(需要加锁进行保护)
