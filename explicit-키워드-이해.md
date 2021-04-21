https://dydtjr1128.github.io/cpp/2019/07/13/Cpp-explicit-keyowrd.html


원치 않은 자동 형변환을 막아주는 역할.


#include <iostream>
class A{
public:
   int num;
   A(int n) : num(n){};
};
void printA(A a){
   std::cout << a.num << std::endl;
}
int main(){
   int n = 26;
   printA(n);
}

위 코드에서 printA(n) 을 호출하게되면, 컴파일러가 알아서 printA( A(n) ) 으로, 자동으로 A클레스로의 형변환을 위해서

A클레스의 기본 생성자를 부르게된다. 이를 원치 않을 경우 생성자에 

explicit A(int n) : num(n){};

위와 같은 키워드를 집어 넣는다.