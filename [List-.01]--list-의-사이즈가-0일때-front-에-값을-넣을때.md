```C++

std::list<int> list;
std::cout << list.size() << std::endl;

list.front() =5;
std::cout << list.front() << std::endl;
std::cout << list.size() << std::endl;

```

결과

0
5
5



==================================================================

std::list<int> list; 로 생성했으므로

사이즈는 0이다.

이때 정의되지 않은 행동인 (안에 노드가 하나도 없을 것인데..)

첫번째 노드의 value 에 5를 집어넣었더니

사이즈가 5가 되었다 ;;;

아마도 메모리 침범이 일어나는 것 같은데 이것까지 리코딩해야 할까..?

나중에 테스터기 돌릴때 다시 생각해봐야겠다.