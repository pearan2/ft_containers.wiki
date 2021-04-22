```C++

int		main()
{
	std::list<int> list;
	std::cout << list.size() << std::endl;
	list.pop_back();
	//list.pop_front();
}

```

결과 : 


honlee@c8r6s14 basic_func_example % ./a.out 
0
a.out(84664,0x106cf6dc0) malloc: *** error for object 0x7ffee9e606f8: pointer being freed was not allocated
a.out(84664,0x106cf6dc0) malloc: *** set a breakpoint in malloc_error_break to debug
zsh: abort      ./a.out


따라서 정의되지 않은 행동인 것을 알 수 있다. 나는 그냥 return ; 해주는 걸로 함.