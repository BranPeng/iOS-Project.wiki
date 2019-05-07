`语言播报功能`    `AVSpeechSynthesizer`

1、前言

```
最近在开发过程中需要使用的语言播报功能，研究了一下发现AVSpeechSynthesizer可以达到需求。
```

2、介绍

```
   从IOS5开始，IOS系统已经在siri上集成了语音合成的功能，但是是私有API。但是在IOS7，新增了一个简单的API----AVSpeechSynthesizer来做这件事情。使用苹果提供的AVSpeechSynthesizer语音合成器，可以通过简单的代码做到朗读文本。
```

3、实现

```
AVSpeechSynthesizer speechSynthesizer = [[AVSpeechSynthesizer alloc] init];

AVSpeechUtterance utterance = [AVSpeechUtterance speechUtteranceWithString:@"如果设置的语言不能识别文本不能生成语音播放"]; 

AVSpeechSynthesisVoice *voiceType = [AVSpeechSynthesisVoice voiceWithLanguage:@"zh-CN"];

utterance.voice = voiceType;

utterance.rate *=0.5;//设置语速

utterance.volume =0.6;//设置音量

[speechSynthesizer speakUtterance:utterance];
```

4 、支持的语言列表:

```
Arabic (ar-SA)

Chinese (zh-CN, zh-HK, zh-TW)

Czech (cs-CZ)

Danish (da-DK)

Dutch (nl-BE, nl-NL)

English (en-AU, en-GB, en-IE, en-US, en-ZA)

Finnish (fi-FI)

French (fr-CA, fr-FR)

German (de-DE)

Greek (el-GR)

Hebrew (he-IL)

Hindi (hi-IN)

Hungarian (hu-HU)

Indonesian (id-ID)

Italian (it-IT)

Japanese (ja-JP)

Korean (ko-KR)

Norwegian (no-NO)

Polish (pl-PL)

Portuguese (pt-BR, pt-PT)

Romanian (ro-RO)

Russian (ru-RU)

Slovak (sk-SK)

Spanish (es-ES, es-MX)

Swedish (sv-SE)

Thai (th-TH)

Turkish (tr-TR)
```