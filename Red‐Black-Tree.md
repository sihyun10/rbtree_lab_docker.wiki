### Red-Black Tree란?  

- 이진 탐색 트리(`BST`)의 한 종류  
- 스스로 균형 잡는 트리 (`self-balancing`)  
- 모든 노드는 `red` or `black`   

`slef-balancing` 하게 만들어줘서 검색, 삽입, 삭제 연산을 모두 `O(log N)`의 시간 복잡도를 보장한다.   
이진 탐색 트리와 달리 최악의 경우에도 균형이 깨지지 않도록 보장한다.   

<br>

Red-Black Tree는 다음과 같은 5가지 특성을 모두 만족해야한다.

> **Red-Black Tree의 특성**(속성)  
> 1. 모든 노드는 Red or Black 이다.
> 2. 루트(`root`) 노드는 Black 이다.
> 3. 모든 `nil(leaf)` 노드는 Black 이다.  
> 4. Red 노드의 부모, 자식 노드는 모두 Black 이다.  
> 5. 임의의 노드에서 자손 `nil` 노드들까지 가는 경로들의 Black 수는 같다. (자기 자신은 카운트에서 제외)   

✲ `nil` 노드?  
 존재하지 않음을 의미하는 노드다.  
 자녀가 없을 때 자녀를 `nil`노드로 표기한다.  
 값이 있는 노드와 동등하게 취급한다.  
 RB트리에서 `leaf`노드는 `nil`노드다.   

