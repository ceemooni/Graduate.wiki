## # problem1
### Description
k-nearest-neighbor estimates는 Linear model보다 덜 stable하지만 Bias가 작은 예측이다. Training data가 충분히 클 경우, k-near-neighbor averaging을 통해 optimal conditional expectation을 구할 수 있다고 생각할 수 있다. 그러나 “차원의 저주”에서 알 수 있듯, 차원이 높은 경우 이 방법은 적절하지 않다.

N개 데이터 관측치가 원점을 중심으로 하는 p차원 단위구에 균등하게 분포한다고 가정하자. 원점으로부터 가장 가깝게 이웃하는 점을 추정하고자 한다. 원점으로부터 가장 가까운 관측치까지 median 거리는 다음과 같이 표현할 수 있다.


> ![](https://latex.codecogs.com/gif.latex?d%28p%2CN%29%3D%281-%5Cfrac%7B1%7D%7B2%7D%5E%5Ctextup%7B1/N%7D%29%5E%5Ctextup%7B1/p%7D)

예를 들어 p=2차원인 원의 N=100인 sample을 가정하면, 원점으로부터 가장 가까운 관측치까지의 거리를 추정했을 때 median값이 약 d(2,100)≈0.08로 비교적 가깝다고 할 수 있다. 하지만 p=8차원 구를 가정한다면, 이 값은 약 d(8,100)≈0.53이다. 즉, 원점에서 가장 가까운 점이 구의 반지름의 절반보다도 먼 거리에 위치한다는 것을 알 수 있다. 따라서 이 점은 더 이상 원점과 가깝다고 할 수 없으며, 원점과 이웃하는 k개의 점에 의한 평균으로 추정한 값은 원점에서의 추정치로 사용하기에 적절하지 않다. 이러한 현상은 작은 sample일수록 더 심하게 나타난다.

위에서 사용한 원점으로부터 가장 가까운 관측치까지 median 거리 공식을 유도해보자.



