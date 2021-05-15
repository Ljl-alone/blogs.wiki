## Effective C++ 读书笔记
-------------------------------------------------------------------------------------------------------------------
#### 一、习惯C++
1. 用const、enum、inline替换define
    * 对于单纯常量，最好以const对象或enum替换#define
```
const double PI = 3.14159；
class GamePlayer {
         enum { NumTurns = 5 };   //或者static const int NUmTurns = 5;
         int scores[NumTurns];
}；
```
    * 对于形似函数的宏（macros），最好改用inline函数替换#define
```
#define CAL_WITH_MAX(a,b)  func((a) > (b)  ?  (a) : (b) )
替换成
template<typename T>
inline void calWithMax(const T& a, const T& b){
         func( a > b  ?  a : b);
}
```
2. 尽可能使用const
    * const使用易错点
```
const char* p;    // 指针本身不是常量，指向的值为常量
char* const p;    // 指针本身为常量，指向的值不是常量
// const出现在星号*左边，表示被指物是常量，出现在星号右边，表示指针自身是常量
```
    * 类的成员函数后面加const
```
class Demo {
          string getName() const;    // 表明这个函数不会对这个类对象的数据成员（准确的说是非静态数据成员）作任何改变
          ....... // 作为一种良好的编程风格，若成员函数并不对数据成员进行修改操作，应尽可能将该成员函数声明为const成员函数 
}
```
    * 当const版本和non-const成员函数有着实质性等价实现时，令non-const版本调用const版本可避免代码重复
```
class TextBlock {
          ......
          const char& operator[] (std::size_t position) const { ... };
          char& operator[] (std::size_t position) {
                 return const_cast<char &> (                       // 将op[] 返回值的const移除
                       static_cast<const TextBlock&>(*this)[position]  // 为*this加上const
                       );                                                                      // 调用const op[]
           };  
};
```
3. 对象初始化
    * 在构造函数的成员初始化列表进行初始化
```
Demo::Demo (const std::string& name, enum gender)  
          : Name(name)      // 使用成员初始化列表进行初始化效率高 
          , Gender(gender)  // 按照声明的顺序被初始化，而非列表顺序
          , Age(age)           // 初始化发生在进入构造函数本体之前
{}                              // 不在构造函数本体内赋值“伪初始化” 
```
-------------------------------------------------------------------------------------------------------------------
#### 二、构造/析构/赋值运算
1. 编译器会为class自动创建默认构造函数、析构函数、copy构造函数、copy assignment操作符
> ps.只有当生成的代码合法且有适当机会证明它有意义时编译器才会为class生成operator =
2. 不需要编译器提供的函数（如上），可将相应的成员函数声明为private且不予实现
```
class Demo {
        private:
                 Demo(const Demo& );   // 只有声明，没有实现
                 Demo & operator = (const Demo& );
};
```
3. virtual析构函数
    - 带多态性质的基类，应该声明一个virtual析构函数
    - 如果class带有任何virtual函数，则也应该要有一个virtual析构函数
    - 若不作为基类使用，或不具备多态性，则不应声明virtual析构函数
4. 析构函数的异常
    - 不要在析构函数内吐出异常
    - 如果在里面调用了可能抛出异常的函数，析构函数应该捕捉异常，然后吞下（不传播）或结束程序
5. 不在构造/析构器中调用virtual函数
    - 构造/析构函数期间不要调用virtual函数，这类调用不会下降到derived class
6. 在operator = 操作符中返回*this的引用
```
class Widget {
      public:
              Widget& operator = (const Widget& rhs){ //同样适用于+=/-=/*=等相关赋值
                   ...                                                       // 返回类型为指向当前对象的引用
                  return *this;                                        // 返回*this
              }
}
```
7. 在operator = 操作符中处理可能的自我赋值
```
class Bitmap { ... };
class Widget {
           Bitmap* bp;
           Widget& operator = (const Widget& rhs){
                        // if(this == &rhs)  return *this  // 自我赋值
                        Bitmap* pOrig= pb;               // 记住原先的pb
                        pb = new Bitmap(*this.pb);   //  令pb指向*pb的一个副本
                        delete pOrig;                         // 删除原先的pb
                        return *this;
           }        
           // 或者采用swap方式
           void swap(Widget& rhs);   // 交换*this和rhs的数据
           Widget& operator = (const Widget& rhs){
                        Widget temp(rhs);  // 为rhs数据制作一份副本
                        swap(temp);          // 将*this数据和上述副本的数据交换
                        return *this;
           }
}
```
8. 继承类在拷贝对象时应拷贝全部内容
```
class PriorityCustomer:public  Customer {
         ......
         PriorityCustomer(const PriorityCustomer& rhs);
         PriorityCustomer & operator = (const PriorityCustomer& rhs);
private:
         int priority;
}
PriorityCustomer::PriorityCustomer(const PriorityCustomer& rhs)
         : Customer(rhs)                           // 调用base class的copy构造函数
         , priority(rhs.priority){
}
PriorityCustomer& PriorityCustomer::operator = (const PriorityCustomer& rhs){
          Customer::operator = (this);       // 对base class成分进行赋值动作
          priority = this.priority;
          return *this;
}
```
-------------------------------------------------------------------------------------------------------------------
#### 三、资源管理
1. toadd

-------------------------------------------------------------------------------------------------------------------
#### 四、设计与声明
1. toadd

-------------------------------------------------------------------------------------------------------------------
#### 五、实现
1. toadd
 


-------------------------------------------------------------------------------------------------------------------





