Welcome to the pretrained-salsanext wiki!


# ONNX 파일만들기


## exportONNXNetwork

신경망을 ONNX 모델 형식으로 내보내기

[페이지 내 모두 축소](javascript:void(0);)



### 구문

```
exportONNXNetwork(net,filename)
exportONNXNetwork(net,filename,Name,Value)
```



### 설명

[예제](https://www.mathworks.com/help/releases/R2021b/deeplearning/ref/exportonnxnetwork.html#mw_03730e96-662c-446c-a958-f1509c3c9126)

`exportONNXNetwork(net,filename)`은 딥러닝 신경망 `net`을 가중치와 함께 ONNX™ 형식 파일 `filename`으로 내보냅니다. `filename`이 존재하는 경우 `exportONNXNetwork` 함수는 파일을 덮어씁니다.

이 함수를 사용하려면 Deep Learning Toolbox™ Converter for ONNX Model Format 지원 패키지가 필요합니다. 이 지원 패키지가 설치되어 있지 않으면 함수에서 다운로드 링크를 제공합니다.

`exportONNXNetwork(net,filename,Name,Value)`는 하나 이상의 이름-값 쌍 인수로 지정된 추가 옵션을 사용하여 신경망을 내보냅니다.

### 예제

사전 훈련된 SqueezeNet 컨벌루션 신경망을 불러옵니다.

```
net = squeezenet
  DAGNetwork with properties:

         Layers: [68×1 nnet.cnn.layer.Layer]
    Connections: [75×2 table]
     InputNames: {'data'}
    OutputNames: {'ClassificationLayer_predictions'}
```

신경망을 현재 폴더에 `squeezenet.onnx`라는 이름의 ONNX 형식 파일로 내보냅니다. Deep Learning Toolbox Converter for ONNX Model Format 지원 패키지가 설치되어 있지 않은 경우, 필요한 지원 패키지로 연결되는 애드온 탐색기 링크를 함수에서 제공합니다. 지원 패키지를 설치하려면 링크를 클릭한 다음 **설치**를 클릭하십시오.

```
filename = 'squeezenet.onnx';
exportONNXNetwork(net,filename)
```

이제 ONNX 가져오기를 지원하는 모든 딥러닝 프레임워크로 `squeezenet.onnx` 파일을 가져올 수 있습니다.