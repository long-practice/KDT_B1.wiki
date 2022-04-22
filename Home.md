# KDT_B1 wiki
머찐 동화 읽어 주는 AI(프로젝트명 미정)

<br>
<br>

## 소개

> 다양한 목소리로 동화를 읽어주는 서비스를 제공해보자.

<br>
<br>

- _(프로젝트명 미정)_ 프로젝트는 디지털 컨텐츠에 익숙해진 아이들에게 독서를 권장하기 위해 시작된 프로젝트입니다.   
기술의 발달로 태어나면서 스마트폰과 태블릿에 익숙해진 아이들은 더 이상 종이 책을 찾지 않습니다.   
독서가 부족한 상황이 지속되며 자연히 어휘력은 떨어지고 이러한 현상은 사회적인 문제로 거론되고 있습니다.   

<br>

_'왜 동화인가?'_   

<br>

- 독서하는 습관을 형성하는 것은 아주 어려운 일입니다.   
그렇기에 어린 시절부터 차곡차곡 쌓아 올려야 성과를 낼 수 있다고 생각헤 어린이 컨텐츠를 기준으로 세웠습니다.
하지만 대부분의 컨텐츠는 유료로 제공되고 무료 컨텐츠는 퀄리티가 좋지 못합니다. 그래서 저희는 가성비와 확장성을 주 목표로 정했습니다.   

<br>

저희 KDT B-1 팀은 앞선 문제를 해소하고자 동화를 읽어 주는 AI 프로젝트를 시작하게 되었습니다. 


<br>
<br>


## 아키텍쳐
> 서비스 사이클

<br>
<br>

- 저희 (프로젝트명) 은/는 다음과 같은 구조로 구성 되어 있습니다. 

<br>
<br>

<center><img src="https://user-images.githubusercontent.com/55124037/163768644-8aa3038d-6fb0-40e6-8f45-632d24e66428.png" width= 80% height= auto></center>


<br>
<br>


## Model
> 활용한 모델은 Tacotron2와 Wavenet모델을 사용해서 TTS(Text to Speech)를 구성

### Multi-Speaker Tacotron2
입력: 텍스트 / 출력: 음성 데이터와 멜스펙트로그램<br>
최초 입력 텍스트에 대해 문자단위로 임베딩을 진행해주는데, 이 때 초성 자음과 종성 자음은 반드시 구분해주어야 함<br>
<br>

<center><img src="https://user-images.githubusercontent.com/83870423/164704769-5d419afc-9620-4e30-93c1-8cc5a730af22.png" width = 80% height = auto></center>

<br>

#### 세부구조
tacotron2의 구조는 세부적으로 4단계로 구성된다.<br>
1. 인코더(Encoder): 입력된 문자들로부터 특징을 추출하는 단계<br>
2. 디코더(Decoder): 추출된 context vector로 부터 음성을 만들어내는데 사용되는 멜스펙트로그램과 음성생성 종료확률 생성하는 단계<br>
3. 어텐션(Attention): 인코더와 디코더 중간에 위치하며, 문장의 어느 부분에 집중할 것인지 결정하는 단계<br>
4. 보코더(Vocoder): 멜스펙트로그램으로부터 음성을 생성하는 단계<br>
<br>
추가적으로 하나의 모델을 통해 다중 화자를 지원하기위해 인코더와 디코더 연산 중간에 Speaker Embedding 값이 들어가고<br>
화자별로 인코더와 디코더에서 각기 다른 연산이 이루어지게 됨<br>
<br>
<br>

#### 학습
Total loss = BCE + MSE<br>
1. MSE(Mean Squared Error): Tacotron 모델에서 생성된 멜스펙트로그램과 실제 멜스펙트로그램의 차이
2. BCE(Binary Cross Entropy): Tacotron에서 예측한 종료 확률과 실제 종료여부와 차이<br>
<br>

위에서 발생한 Total loss를 줄여나가는 방식으로 모델을 학습<br>
<br>

### WaveNet



## Backend
> backend 설명

<br>
<br>

<br>
<br>


## API
> api

<br>
<br>

<br>
<br>


## User Interface
> interface 예상

<center><img src="https://user-images.githubusercontent.com/55124037/163715562-b428b988-729d-4dbf-9e8a-764ca38c5550.png" width= 55% height= auto></cent>
<center><img src="https://user-images.githubusercontent.com/55124037/163715570-f3672e54-a327-4ae7-8fb8-081999ef95e9.png" width= 55% height= auto></cent

<br>
<br>