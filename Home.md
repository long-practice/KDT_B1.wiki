# KDT_B1 wiki
머찐 동화책 읽어주는 머찌니

<br>
<br>

## 소개

> 다양한 목소리로 동화를 읽어주는 서비스를 제공해보자.

<br>
<br>

- 머찐 동화책 읽어주는 머찌니 프로젝트는 디지털 컨텐츠에 익숙해진 아이들에게 독서를 권장하기 위해 시작된 프로젝트입니다.   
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


## Architecture
> 서비스 사이클

<br>
<br>

- 저희 머찐 동화책 읽어주는 머찌니 는 다음과 같은 구조로 구성 되어 있습니다. 

<br>
<br>

<center><img src="https://user-images.githubusercontent.com/55124037/165063781-5a92f1a9-23ee-4f64-b7b9-490b36289f66.png" width= 80% height= auto></center>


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
<br>

### WaveNet
입력: 멜스펙트로그램 / 출력: 음성 데이터
보코더의 한 종류로 멜스펙트로그램을 조건으로 음성을 생성하는 모델<br>
음성이 등장 확률을 학습하는 확률론적 모델<br>
<br>

<img src="https://user-images.githubusercontent.com/83870423/164740839-0fae6a8b-03f8-491e-b589-ae44118e55fe.png" width = 80% height = auto>

<br>

#### 세부구조
전반적인 WaveNet의 구성은 30개의 Residual Block으로 구성<br>
각각의 Residual Block은 1. Dilated Causal Convolution과 2. Gated Activation Units로 구성<br>
<br>
  1. Dilated Causal Convolution
  과거의 음성정보들을 이용해 현재 시점의 정보를 생성<br>
    - Causal Convolution: 시간 순서를 고려하여 과거 정보만을 접근하여 정보를 추출<br>
    - Dilated Convolution: 추출 간격을 조절하여 Layer를 적게 쌓아도 더 넓은 수용범위를 갖음<br>
    <br>
    아래 그림처럼 Dilation을 주게 되면 Layer를 많이 쌓지 않아도 넓은 수용범위를 가질 수 있음

  <img src="https://user-images.githubusercontent.com/83870423/164741018-c3edff35-e08b-4f95-9a69-c1ad9281eff2.png" width = 80% height = auto>

<br>
<br>
<br>

  2. Gated Activation Units
  Dilated Convolution에서 생성된 정보를 다음 Layer에 얼마나 전달할지 결정(LSTM의 망각게이트와 유사)<br>
    - filter 경로: Dilated Conv에서 생성된 정보를 가공<br>
    - gate 경로: filter 경로에서 가공된 정보를 다음 Layer에 얼마나 전달할 지 결정<br>
    <br>
    각각의 경로에서 연산된 값들이 element-wise 연산을 거치면 출력 벡터가 계산이 됨<br>
<br>
각각의 Residual Block에서 convolution과 gate를 통과하여 생성된 벡터는 Skip Connection으로 입력과 연결<br>
최종적으로 Softmax distribution을 형성하여 output을 생성<br>
<br>
Softmax를 적용할 때에는 16bit의 음성데이터를 그대로 사용할 경우 65,536차원의 출력벡터가 필요<br>
이대로 Softmax distribution을 연산할 경우 연산량이 너무 많기 때문에 8bit양자화 샘플을 사용<br>
<br>

최종 출력되는 벡터는 256차원의 벡터로 이 벡터에 의해 t시점에서의 출력이 결정<br>
따라서 65,536개의 연속적인 값이 아닌 256개의 이산적인 값(양자화)들 중 아웃풋으로 어떤 값이 분류될 지 확률을 계산<br>
<br>
#### 학습
오차함수로는 모델이 예측한 확률분포와 실제 음성 데이터 값과의 음의 로그 우도(negative log likelihood)를 이용<br>
이에 오차함수를 줄여나가는 방식으로 모델이 학습<br>
<br>
<br>


## Data base
> Data base 구조

#### DB 내 ERD   
- Titles와 Contents는 1:n 관계로 설계
- 제목 table로 동화 목록을 표현하고, 내용 table로 해당 동화 내용과 음성을 표현


<center><img src="https://user-images.githubusercontent.com/55124037/166873379-58f85a12-1114-4dd4-b03d-12f6daa4f58d.png" width= 55% height= auto></center>

<br>
<br>

<br>
<br>


## User Interface
> interface 화면 예시

<center><img src="https://user-images.githubusercontent.com/55124037/166873046-5cb7fa88-4879-4867-8959-637646f566c2.png" width= 55% height= auto></center>
<center><img src="https://user-images.githubusercontent.com/55124037/166873080-054ffbf9-bf67-4531-8988-cad1b9f73428.png" width= 55% height= auto></center>
<center><img src="https://user-images.githubusercontent.com/55124037/166873107-4532e34d-592e-48bd-8ca8-39b49e6d6b10.png" width= 55% height= auto></center>

<br>
<br>