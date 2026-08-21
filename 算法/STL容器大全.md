# 	STL容器大全

![image-20241011142244078](C:\Users\18741\AppData\Roaming\Typora\typora-user-images\image-20241011142244078.png)

## 1.string

### 1.1赋值操作

```c++
//赋值操作
void test01(){
    string str1=("hello world");
    cout << str1 << endl;
    
    string str2(5,'A');
    cout << str2 << endl;
    
    string str3=str2;
    cout << str3 << endl;
    //也可赋值字符
    string str4 ="hello world";
    str4='w';
    cout << str4 << endl;
    //赋值前五个
    str4.assign("hello world",5);
    cout << str4 << endl;
    //区间获取
    string str5="hello world";
    str4.assign(str5,2,3);
    cout << str4 << endl;
    
}
```

### 1.2取值操作

```c++
//取值操作
void test02(){
    string str1="hello world";
    cout << str1[1] << " " << str1.at(1) << endl;
    str1[1]='E';
    str1.at(6)='H';
    cout << str1 << endl;
    //两种取数据的区别
    //[]:越界不会异常但是,at()越界会异常
    
}
```

### 1.3拼接操作

```c++
//拼接操作
void test03(){
    string str1="hello";
    str1+="world";
    cout << str1;
    
    string str2="world";
    cout << str1 + str2 << endl;
    
    string str3="hello";
    string str4="world";
    str3.append(str4,2,3);//追加第2个后的3个
    cout << str3 << endl;
    
    string str5="hello";
    str5.append("world",3);
    cout << str5 << endl;
   
}
```

### 1.4查找替换操作

```c++
//查找替换操作
void test04(){
    string str1="http://www.sex.777.sex.com.sex";
    while(1){
        int ret=str1.find("sex");//找到返回位置,没找到会返回-1
        if(ret==-1)
        break;
        str1.replace(ret,3,"***");
    }
    cout << str1 << endl;
    
}
```

### 1.5字符串比较、翻转以及子串操作

```c++
//字符串比较翻转以及子串操作
void test05(){
    string str1="hehe";
    string str2="haha";
    if(str1.compare(str2)==0)
    cout << "相等" << endl;
    else if(str1.compare(str2)>0)
    cout << "大于" << endl;
    else if(str1.compare(str2)<0)
    cout << "小于" << endl;
    if(str1>str2)//(也可以直接比较)
    cout << "大于" << endl;
    //子串
    string str3=str2.substr(1,3);
    cout << str3 << endl;
    //翻转
     string reversedStr2 = str2;
     reverse(reversedStr2.begin(), reversedStr2.end()); // 反转字符串  
    cout << reversedStr2 << endl; // 输出 "ahah"  
}
```

### 1.6插入删除操作

```c++
//插入删除操作
void test06(){
    string str1="hello";
    str1.insert(2,"####");
    cout << str1 << endl;
    str1.erase(2,3);
    cout << str1 << endl;
    str1.erase(0,str1.size());
    cout << str1 << endl;
    cout << str1.size() << " " <<str1.capacity() <<endl;
}
```

## 2.vector

### 2.1插入操作

```c++
void test01(){
    vector<int> v1;
    v1.push_back(10);
    v1.push_back(20);
    v1.push_back(30);
    v1.push_back(50);
    v1.push_back(40);
    //遍历(一般不使用迭代器来遍历)
    //定义迭代器iterator保存起始迭代器
    vector<int>::iterator it=v1.begin();
    for(;it!=v1.end();it++)
    cout <<*it<< " " ;
    cout << endl;
}
```

### 2.2大小容积

```c++
//大小容积 capacity size
void test02(){
    vector<int> v1;
    cout << v1.capacity() <<" " << v1.size() << endl;
    
}
```

### 2.3定义 区间赋值操作

```c++
//定义 区间赋值 assign empty
void test03(){
    vector<int> v1(5,100);
    for(int i=0;i<v1.size();i++)
    cout << v1[i] << " ";
    cout << endl;
    
    vector<int> v2;
    v2=v1;
    vector<int> v3;
    v3.assign(v2.begin(),v2.end());
    for(int i=0;i<v3.size();i++)
    cout << v2[i] << " ";
    cout << endl;
    
    v3.assign(10,10);
    v3.swap(v2);//交换(没啥用)
    for(int i=0;i<v2.size();i++)
        cout << v2[i] << " ";
        cout << endl; 
    for(int i=0;i<v3.size();i++)    
        cout << v3[i] << " ";
        cout << endl;
    
    vector<int> v4;
    if(v4.empty())
        cout << "容器为空" << endl;
    else
        cout << "容器不为空" << endl;
    
}

```

### 2.4访问操作

```c++
//访问操作resize front back at
void test04(){
    vector<int> v1(10,20);
    for(int i=0;i<v1.size();i++)
    cout << v1[i] << " ";
    cout << endl;
    
    //过大补元素3，过小会直接删掉
    v1.resize(16,3);
    for(int i=0;i<v1.size();i++)
    cout << v1[i] << " ";
    cout << endl;
    
    cout << v1.front() << " " << v1.back() << endl;//返回头尾元素
    cout << v1[2] << " " << v1.at(2) << endl;//访问第3个元素
    v1.at(1)=200;
    for(int i=0;i<v1.size();i++)
    cout << v1[i] << " ";
    cout << endl;
    
}

```

### 2.5插入删除操作

```c++
//插入删除操作pop_back insert sort
void test05(){
    vector<int> v1;
    v1.push_back(10);
    v1.push_back(20);
    v1.push_back(30);
    v1.push_back(50);
    v1.push_back(40);
    v1.pop_back();//尾部删除操作
    v1.insert(v1.begin()+2,3,500);//区间插入(迭代器类型所以v1.begin)
    for(int i=0;i<v1.size();i++)
    cout << v1[i] << " ";
    cout << endl;
    
    v1.erase(v1.begin()+2,v1.begin()+6);//区间删除（左闭右开		区间）
    for(int i=0;i<v1.size();i++)
    cout << v1[i] << " ";
    cout << endl;
    
    cout <<"排序之后" << endl;
    sort(v1.begin(),v1.end());
    for(int i=0;i<v1.size();i++)
    cout << v1[i] << " ";
    cout << endl;
    
    
    v1.clear();//清空 之后容量不变但是大小为0了
}
```

### 2.6二维

```c++
//二维
void test06(){
    vector<int> v1(5,100);
    vector<int> v2(5,1000);
    vector<int> v3(5,10000);
    vector< vector<int> > v;
    v.push_back(v1);
    v.push_back(v2);
    v.push_back(v3);
    for(int i = 0; i < v.size(); i++) {  
        for(int j = 0; j < v[i].size(); j++) {  
            cout << v[i][j] << " ";  
        }  
        cout << endl; 
    } 
}
//二维    
void test07() {
    // 声明一个 3x3 的二维 vector，并初始化为 0
    vector<vector<int>> matrix(3, vector<int>(3, 0));

    // 对矩阵进行初始化
    int value = 1;
    for (int i = 0; i < 3; ++i) {
        for (int j = 0; j < 3; ++j) {
            matrix[i][j] = value++;
        }
    }

    // 输出矩阵
    for (int i = 0; i < 3; ++i) {
        for (int j = 0; j < 3; ++j) {
            cout << matrix[i][j] << " ";
        }
        cout << endl;
    }
}    
```

### 2.7嵌套

```c++
//嵌套    
void test08() {
    // 1. vector of pairs
    vector<pair<int, string>> vecPair;
    vecPair.push_back({1, "Apple"});
    vecPair.push_back({2, "Banana"});
    vecPair.push_back({3, "Cherry"});
    
    cout << "Vector of pairs:" << endl;
    for (const auto& p : vecPair) {
        cout << p.first << ": " << p.second << endl;
    }
    cout << endl;

    // 2. vector of maps
    vector<map<int, string>> vecMap;
    map<int, string> map1;
    map1[1] = "One";
    map1[2] = "Two";
    map1[3] = "Three";
    
    map<int, string> map2;
    map2[4] = "Four";
    map2[5] = "Five";
    map2[6] = "Six";
    
    vecMap.push_back(map1);
    vecMap.push_back(map2);

    cout << "Vector of maps:" << endl;
    for (const auto& m : vecMap) {
        for (const auto& kv : m) {
            cout << kv.first << ": " << kv.second << endl;
        }
        cout << endl;
    }

    // 3. 3D vector
    vector<vector<vector<int>>> vec3D(2, vector<vector<int>>(2, vector<int>(2, 0)));
    vec3D[0][0][0] = 1;
    vec3D[0][0][1] = 2;
    vec3D[0][1][0] = 3;
    vec3D[0][1][1] = 4;
    vec3D[1][0][0] = 5;
    vec3D[1][0][1] = 6;
    vec3D[1][1][0] = 7;
    vec3D[1][1][1] = 8;

    cout << "3D vector:" << endl;
    for (const auto& matrix : vec3D) {
        for (const auto& row : matrix) {
            for (int elem : row) {
                cout << elem << " ";
            }
            cout << endl;
        }
        cout << endl;
    }
}    
```

## 3.deque

### 3.1头插尾插删除区间插入

```c++
//打印  
void print(deque<int> &d) {  
    for (auto i = d.begin(); i != d.end(); i++)  
        cout << *i << " ";  
    cout << endl;  
}  
    //头插尾插删除区间插入
    void test01(){
        deque<int> d1;
        d1.push_back(1);
        d1.push_back(2);
        d1.push_back(3);
        d1.push_front(4);
        d1.push_front(5);
        d1.push_front(6);
        print(d1);
        cout << "大小：" << d1.size() << endl;
        d1.pop_back();
        d1.pop_front();
        d1.insert(d1.begin()+1,3,100);
        d1.insert(d1.begin()+4,300);
        printf(d1);
    }
```

### 3.2寻找数据

```c++
//寻找数据
void test02(){
    deque<int> d1;
    d1.push_back(1);
    d1.push_back(2);
    d1.push_back(3);
    d1.push_front(4);
    d1.push_front(5);
    d1.push_front(6);
    print(d1);
    cout << d1.at(2) << " " << d1.back() << " " << d1.front() << endl;
    cout << d1.size() << endl;
    if(!d1.empty())
        cout << "容器不为空" << endl; 
    //预留空间
    d1.resize(16,1) ;
    print(d1);
    //区间删除
    d1.erase(d1.begin()+1,d1.end()-2);//区间删除
    print(d1);
    d1.erase(d1.begin()+1);//位置删除
    print(d1);
    d1.clear();//清空
    cout << endl;
}
```

### 3.3案例

![](C:\Users\18741\Pictures\Screenshots\屏幕截图 2024-08-05 184637.png)

```c++
#include <iostream>
#include <vector>
#include <deque>
#include <algorithm>
#include <cstdlib>  // for rand
#include <ctime>    // for time
using namespace std;

// 定义 Person 类
struct Person {
    string name;
    float score;

    // 构造函数
    //Person(string n, float s) : name(n), score(s) {}
    //以下for循环可以代替上面的构造函数
	 for (int i = 0; i < 5; i++) {
        Person p;
        p.name = "选手" + string(1, tmpName[i]);
        p.score = 0.0f;
        v.push_back(p);
    }

    
};

// 创建选手
void creatPerson(vector<Person>& v) {
    string tmpName = "ABCDE";
    
    for (int i = 0; i < 5; i++) {
        string name = "选手";
        name += tmpName[i];
        v.push_back(Person(name, 0.0f));
    }
}

void example() {
    vector<Person> v;
    // 创建选手
    creatPerson(v);

    // 遍历选手
    for (auto& person : v) {
        deque<float> d; // 定义一个 deque 存放 10 个评委分数

        // 生成10个评委打分
        for (int j = 0; j < 10; j++) {
            d.push_back(rand() % 41 + 60); 
        }

        // 对分数排序
        sort(d.begin(), d.end());

        // 去掉最高分和最低分
        d.pop_back();  // 去掉最高分
        d.pop_front(); // 去掉最低分

        // 打印处理后的分数
        for (auto i = d.begin(); i != d.end(); i++) {
            cout << *i << " ";  
        }
        cout << endl; 

        // 计算平均分
        float sum = 0.0f;
        for (auto score : d) {
            sum += score;
        }
        person.score = sum / d.size();

        // 打印选手的最终得分
        cout << person.name << " 的平均分：" << person.score << endl;
    }
}

int main() {  
    // 为随机数生成器设置种子
    srand(time(0));
    
    example();
    return 0;  
}

```

## 4stack

![](C:\Users\18741\Pictures\Screenshots\屏幕截图 2024-08-06 092421.png)

### **4.1注意：**

只有栈顶端的元素才有机会被外界取用，没有迭代器不提供整体的遍历功能

### 4.2出入遍历顶部

```c++
//先进后出
void test01(){
    stack<int> s;
    s.push(10);//入栈
    s.push(20);
    s.push(30);
    s.push(40);
    s.push(50);
    if(!s.empty()){
        cout << "大小：" << s.size() << endl;
        while(!s.empty()){
            cout << s.top() << " "; //遍历栈顶元素
            s.pop();//出栈
        }
        cout << endl;
    }
}
```

## 5.queue

![](C:\Users\18741\Pictures\Screenshots\屏幕截图 2024-08-06 095617.png)

### 5.1出入删除

```c++
//先进先出
void test01(){
    queue<int> s;
    s.push(10);//入栈
    s.push(20);
    s.push(30);
    s.push(40);
    s.push(50);
    if(!s.empty()){
        cout << "大小：" << s.size() << endl;
        while(!s.empty()){
            cout << s.front() << " ";//返回队头元素
            s.pop();
        }
        cout << endl;
    }
    
    
    s.push(10);
    s.push(20);
    s.push(30);
    s.push(40);
    s.push(50);
    cout << s.back() << endl;//返回队尾元素
        
}
```

## 6.list

![](C:\Users\18741\Pictures\Screenshots\屏幕截图 2024-08-06 100645.png)

### 6.1头插尾插排序翻转

```c++
void test01(){
    list<int> l1;
    l1.push_back(10);
    l1.push_back(20);
    l1.push_back(30);
    l1.push_front(40);
    l1.push_front(50);
    l1.push_front(60);
    
    print(l1);
    //list容器迭代器是双向的 不支持+一个数,但是支持++
    
    auto j=l1.begin();
    for(int i=0;i<3;i++)
        j++;
    l1.insert(j,3,100);
    print(l1);
    
    //排序
    //stl容器只提供随机访问迭代器的算法而我们的list是双向的迭代器
    l1.sort();//不能直接sort(l1.begin(),l1.end());
    print(l1);
    //翻转
    l1.reverse();
    print(l1);
}
```

## 7.set

<img src="C:\Users\18741\Pictures\Screenshots\屏幕截图 2024-08-07 160158.png"  />

![](C:\Users\18741\Pictures\Screenshots\屏幕截图 2024-08-07 165801.png)

### 7.1顺序倒序插入

```c++
  
// 仿函数修改排序顺序  
// 重载小于号  
class MyGreater {  
public:  
    bool operator()(int v1, int v2) const {  // 添加了 const  
        return v1 > v2;  
    }  
};  
  
void print1(set<int> &s) {  
    auto it = s.begin();  
    for (; it != s.end(); it++)  
        cout << *it << " ";  
    cout << endl;  
}  
  
void print2(set<int, MyGreater> &s) {  
    auto it = s.begin();  
    for (; it != s.end(); it++)  
        cout << *it << " ";  
    cout << endl;  
}  
  
void test01() {  
    
    set<int> s2;
    s2.insert(30);  
    s2.insert(10);  
    s2.insert(20);  
    s2.insert(50);  
    s2.insert(40); 
    
    set<int, MyGreater> s1;  
    s1.insert(30);  
    s1.insert(10);  
    s1.insert(20);  
    s1.insert(50);  
    s1.insert(40);  
    print2(s1);  
    print1(s2);
} 
```

### 7.2寻找

```c++
void test02() {  
    
    set<int> s2;
    s2.insert(30);  
    s2.insert(10);  
    s2.insert(20);  
    s2.insert(50);  
    s2.insert(40); 
   
    print1(s2);

    auto ret=s2.find(50);
    if(ret!=s2.end()){
        cout << "找到的位置和结果分别为："<< *ret << endl;
    }
    
    cout << s2.count(50) << endl;
    
    
} 
```

### 7.3上下限

```c++
void test03(){
    set<int> s2;
    s2.insert(30);  
    s2.insert(10);  
    s2.insert(20);  
    s2.insert(50);  
    s2.insert(40); 
    
    auto ret=s2.lower_bound(40);
    if(ret!=s2.end())
        cout << "下限为：" << *ret << endl;
        
    ret=s2.upper_bound(40);
    if(ret!=s2.end())
        cout << "上限为：" << *ret << endl;
    
}

```

## 8.multiset

### 8.1允许重复插入，其他和set一样

```c++
void test01(){
    multiset <int> s1;
    s1.insert(10);
    s1.insert(30);
    s1.insert(30);
    s1.insert(70);
    s1.insert(50);
    for(auto it=s1.begin();it!=s1.end();it++)
        cout << *it << " ";
    cout << endl;       
}
```

## 9.pair

### 9.1取值操作

```c++
void test01(){
    //方式一
    pair<int,string> p1(100086,"移动");
    //方式二
    pair<int,string> p2=make_pair(9527,"星爷");
    
    cout << p1.first << endl;
    cout << p1.second << endl;
    cout << p2.first << endl;
    cout << p2.second << endl;

}
```

### 9.2pair简单案例《最小距离对》

```c++
#include <iostream>
#include <vector>
#include <algorithm>
#include <climits>

using namespace std;

int main() {
    // 读取输入
    int n;
    cin >> n;
    vector<int> numbers(n);
    for (int i = 0; i < n; ++i) {
        cin >> numbers[i];
    }

    // 处理空输入或单个元素的情况
    if (n < 2) {
        cout << "输入的数组长度不足以计算最小距离对" << endl;
        return 0;
    }

    // 将数组排序
    sort(numbers.begin(), numbers.end());

    // 寻找最小距离对
    int minDist = INT_MAX;
    pair<int, int> minPair;

    for (int i = 1; i < n; ++i) {
        int dist = numbers[i] - numbers[i - 1];
        if (dist < minDist) {
            minDist = dist;
            minPair = make_pair(numbers[i - 1], numbers[i]);
        }
    }

    // 输出结果
    cout << minPair.first << " " << minPair.second << " " << minDist << endl;

    return 0;
}

```



## 10.map

![](C:\Users\18741\Pictures\Screenshots\屏幕截图 2024-08-08 155639.png)

### 10.1插入操作（类做法）

```c++
class Person{
    friend void print(map<int,Person> &m);//设为友元来访问私有元素
    private:
        int num;
        string name;
        float score;
    public:
    Person(){}
    Person(int sum,string name,float score)
    {
        this->num=num;
        this->name=name;
        this->score=score;
    }
        
};

void print(map<int,Person> &m){
    for(auto it=m.begin();it!=m.end();it++){
        //*it等价于pair<int,Person>
        cout << (*it).first << " " << (*it).second.name << " " << (*it).second.score << endl;
    }
}


void test01(){
    map<int,Person>m;
    //方式1
    m.insert(pair<int,Person>(103,Person(103,"lucy",88.8f)));
    //方式2
    m.insert(make_pair(101,Person(101,"bob",88.8f)));
    //方式3
    m.insert(map<int,Person>::value_type(102,Person(102,"tom",66.6f)));
    //方式4(一定确保key值存在否则会自动新建一个key值默认0)
    m[104]=Person(104,"jerry",99.9f);
    
    print(m);
    
    
}
```

### 10.2删除操作

```c++
void test02() {
    map<int, Person> m;
    m.insert(pair<int, Person>(103, Person(103, "lucy", 88.8f)));
    m.insert(make_pair(101, Person(101, "bob", 88.8f)));
    m.insert(map<int, Person>::value_type(102, Person(102, "tom", 66.6f)));
    m[104] = Person(104, "jerry", 99.9f);

    // 删除key为103的元素
    m.erase(103);
    cout << "After erasing key 103:" << endl;
    print(m);

    // 删除区间[101, 104)的所有元素
    m.erase(m.find(101), m.find(104));
    cout << "After erasing range [101, 104):" << endl;
    print(m);

    // 清空map中的所有元素
    m.clear();
    cout << "After clearing the map:" << endl;
    print(m); // 这里会打印空行
}
```

### 10.3查找操作

```c++
void test03() {
    map<int, Person> m;
    m.insert(pair<int, Person>(103, Person(103, "lucy", 88.8f)));
    m.insert(make_pair(101, Person(101, "bob", 88.8f)));
    m.insert(map<int, Person>::value_type(102, Person(102, "tom", 66.6f)));
    m[104] = Person(104, "jerry", 99.9f);

    // 查找key为102的元素
    auto it = m.find(102);
    if (it != m.end()) {
        cout << "Found key 102: " << it->second.name << " " << it->second.score << endl;
    } else {
        cout << "Key 102 not found." << endl;
    }

    // 统计key为101的元素个数
    cout << "Count of key 101: " << m.count(101) << endl;

    // 获取key大于等于102的第一个元素
    auto lower = m.lower_bound(102);
    if (lower != m.end()) {
        cout << "Lower bound of key 102: " << lower->first << " " << lower->second.name << endl;
    }

    // 获取key大于102的第一个元素
    auto upper = m.upper_bound(102);
    if (upper != m.end()) {
        cout << "Upper bound of key 102: " << upper->first << " " << upper->second.name << endl;
    }

    // 获取key为103的上下限范围
    auto range = m.equal_range(103);
    cout << "Equal range of key 103:" << endl;
    for (auto it = range.first; it != range.second; ++it) {
        cout << it->first << " " << it->second.name << endl;
    }
}

```

### 10.4结构体做法

```c++
#include <bits/stdc++.h>

using namespace std;

struct Person {
    int num;
    string name;
    float score;

    // 构造函数
    Person() : num(0), name(""), score(0.0f) {}
    Person(int num, string name, float score) : num(num), name(name), score(score) {}
};

void print(map<int, Person>& m) {
    for (auto it = m.begin(); it != m.end(); it++) {
        cout << it->first << " " << it->second.name << " " << it->second.score << endl;
    }
}

void test01() {
    map<int, Person> m;
    // 插入操作
    m.insert(pair<int, Person>(103, Person(103, "lucy", 88.8f)));
    m.insert(make_pair(101, Person(101, "bob", 88.8f)));
    m.insert(map<int, Person>::value_type(102, Person(102, "tom", 66.6f)));
    m[104] = Person(104, "jerry", 99.9f);

    print(m);
}

void test02() {
    map<int, Person> m;
    m.insert(pair<int, Person>(103, Person(103, "lucy", 88.8f)));
    m.insert(make_pair(101, Person(101, "bob", 88.8f)));
    m.insert(map<int, Person>::value_type(102, Person(102, "tom", 66.6f)));
    m[104] = Person(104, "jerry", 99.9f);

    // 删除key为103的元素
    m.erase(103);
    cout << "After erasing key 103:" << endl;
    print(m);

    // 删除区间[101, 104)的所有元素
    m.erase(m.find(101), m.find(104));
    cout << "After erasing range [101, 104):" << endl;
    print(m);

    // 清空map中的所有元素
    m.clear();
    cout << "After clearing the map:" << endl;
    print(m); // 这里会打印空行
}

void test03() {
    map<int, Person> m;
    m.insert(pair<int, Person>(103, Person(103, "lucy", 88.8f)));
    m.insert(make_pair(101, Person(101, "bob", 88.8f)));
    m.insert(map<int, Person>::value_type(102, Person(102, "tom", 66.6f)));
    m[104] = Person(104, "jerry", 99.9f);

    // 查找key为102的元素
    auto it = m.find(102);
    if (it != m.end()) {
        cout << "Found key 102: " << it->second.name << " " << it->second.score << endl;
    } else {
        cout << "Key 102 not found." << endl;
    }

    // 统计key为101的元素个数
    cout << "Count of key 101: " << m.count(101) << endl;

    // 获取key大于等于102的第一个元素
    auto lower = m.lower_bound(102);
    if (lower != m.end()) {
        cout << "Lower bound of key 102: " << lower->first << " " << lower->second.name << endl;
    }

    // 获取key大于102的第一个元素
    auto upper = m.upper_bound(102);
    if (upper != m.end()) {
        cout << "Upper bound of key 102: " << upper->first << " " << upper->second.name << endl;
    }

    // 获取key为103的上下限范围
    auto range = m.equal_range(103);
    cout << "Equal range of key 103:" << endl;
    for (auto it = range.first; it != range.second; ++it) {
        cout << it->first << " " << it->second.name << endl;
    }
}

int main() {
    test01();
    cout << "-----" << endl;
    test02();
    cout << "-----" << endl;
    test03();

    return 0;
}
```

### 10.5map的简单案例《统计字符频率》

```c++
#include <iostream>
#include <map>
#include <string>

using namespace std;

int main() {
    // 读取输入字符串
    string s;
    getline(cin, s);

    // 创建一个 map 来存储每个字符及其出现次数
    map<char, int> charCount;

    // 遍历字符串并计算每个字符的频率
    for (char c : s) {
        charCount[c]++;
    }

    // 按字典序输出每个字符及其频率
    for (const auto& entry : charCount) {
        cout << entry.first << " " << entry.second << endl;
    }

    return 0;
}

```

## 11.multimap

### 11.1系列函数

```c++
//map: 键唯一，更新键的值会覆盖旧值，适用于需要每个键只有一个值的场景。
//multimap: 键可以重复，每个键可以有多个值，适用于需要存储重复键的场景。
#include <iostream>
#include <map>

using namespace std;

void test01() {
    // 创建一个 multimap
    multimap<int, string> mm;

    // 插入元素
    mm.insert(make_pair(1, "apple"));
    mm.insert(make_pair(2, "banana"));
    mm.insert(make_pair(1, "apricot"));
    mm.insert(make_pair(3, "cherry"));
    mm.insert(make_pair(2, "blueberry"));

    // 输出 multimap 的内容
    cout << "Multimap 内容:" << endl;
    for (auto it = mm.begin(); it != mm.end(); ++it) {
        cout << it->first << " -> " << it->second << endl;
    }

    // 查找具有键 1 的元素
    cout << "\n查找键为 1 的元素:" << endl;
    auto range = mm.equal_range(1);
    for (auto it = range.first; it != range.second; ++it) {
        cout << it->first << " -> " << it->second << endl;
    }

    // 计数具有键 2 的元素
    cout << "\n键为 2 的元素个数: " << mm.count(2) << endl;

    // 删除具有键 2 的所有元素
    mm.erase(2);

    // 输出删除后的 multimap 内容
    cout << "\n删除键为 2 的元素后的 multimap 内容:" << endl;
    for (auto it = mm.begin(); it != mm.end(); ++it) {
        //it->first等价于(*it).first
        cout << (*it).first << " -> " << it->second << endl;
    }

    // 清空 multimap
    mm.clear();
    cout << "\n清空 multimap 后，size: " << mm.size() << endl;
}

int main() {
    test01();
    return 0;
}

```

### 11.2案例《字符频率统计》

```c++
#include <iostream>
#include <map>
#include <string>

using namespace std;

void testMultimap() {
    // 读取输入字符串
    string s;
    getline(cin, s);

    // 创建 multimap 来存储字符及其出现次数
    multimap<int, char> freqMap;

    // 临时 map 用于计算字符频率
    map<char, int> tempCountMap;

    // 统计每个字符的出现次数
    for (char c : s) {
        tempCountMap[c]++;
    }

    // 将字符及其出现次数插入 multimap
    for (const auto& entry : tempCountMap) {
        freqMap.insert(make_pair(entry.second, entry.first));
    }

    // 按频率输出字符及其出现次数
    cout << "字符及其出现次数：" << endl;
    for (auto it = freqMap.rbegin(); it != freqMap.rend(); ++it) {
        cout << it->second << " " << it->first << endl;
    }
}

int main() {
    testMultimap();
    return 0;
}
```

## 12.unordered_map  multimap unordered_set multiset set map

### 12.1四者区别

```c++
#include <iostream>
#include <unordered_map>
#include <map>
#include <set>
#include <string>

using namespace std;

int main() {
    // unordered_map 示例
    unordered_map<int, string> umap;
    umap[1] = "one";
    umap[2] = "two";
    umap[3] = "three";

    cout << "unordered_map:" << endl;
    for (const auto& pair : umap) {
        cout << pair.first << ": " << pair.second << endl;
    }
    cout << endl;

    // multimap 示例
    multimap<int, string> mmap;
    mmap.insert({1, "one"});
    mmap.insert({1, "uno"});
    mmap.insert({2, "two"});

    cout << "multimap:" << endl;
    for (const auto& pair : mmap) {
        cout << pair.first << ": " << pair.second << endl;
    }
    cout << endl;

    // unordered_set 示例
    unordered_set<int> uset = {1, 2, 3, 4, 5};

    cout << "unordered_set:" << endl;
    for (int num : uset) {
        cout << num << " ";
    }
    cout << endl << endl;

    // multiset 示例
    multiset<int> mset = {1, 2, 2, 3, 4, 5};

    cout << "multiset:" << endl;
    for (int num : mset) {
        cout << num << " ";
    }
    cout << endl << endl;

    // set 示例
    set<int> s;
    s.insert(1);
    s.insert(2);
    s.insert(3);

    cout << "set:" << endl;
    for (int num : s) {
        cout << num << " ";
    }
    cout << endl << endl;

    // map 示例
    map<int, string> m;
    m[1] = "one";
    m[2] = "two";
    m[3] = "three";

    cout << "map:" << endl;
    for (const auto& pair : m) {
        cout << pair.first << ": " << pair.second << endl;
    }
    cout << endl;

    return 0;
}
```

### 12.2区别解释

### 区别：

1. **键的唯一性**：
	- `unordered_map`、`map` 和 `unordered_set`、`set` 保证每个键或元素是唯一的。
	- `multimap` 和 `multiset` 允许有重复的键或元素。
2. **元素排序**：
	- `map` 和 `set` 根据键或元素的值自动进行排序（默认是升序）。
	- `multimap` 和 `multiset` 也根据键的值自动进行排序，但允许键值相同的多个元素。
	- `unordered_map` 和 `unordered_set` 不保证元素的顺序。
3. **底层数据结构**：
	- `unordered_map` 和 `unordered_set` 基于哈希表实现。
	- `map`、`set`、`multimap` 和 `multiset` 基于平衡二叉树（通常是红黑树）实现。

### 时间复杂度：

1. **平均情况**：
	- `unordered_map` 和 `unordered_set`：大多数操作（如插入、查找和删除）具有平均 O(1) 的时间复杂度。
	- `map`、`set`、`multimap` 和 `multiset`：大多数操作（如插入、查找和删除）具有 O(log n) 的时间复杂度。
2. **最坏情况**：
	- `unordered_map` 和 `unordered_set`：在哈希冲突较多的情况下，某些操作的时间复杂度可能退化到 O(n)。
	- `map`、`set`、`multimap` 和 `multiset`：最坏情况下的操作时间复杂度仍然是 O(log n)。

### 适用场景：

- **`unordered_map`**：当你需要快速访问元素，并且不关心元素的顺序时。
- **`multimap`**：当你需要一个键对应多个值，并且希望保持插入顺序时。
- **`unordered_set`**：当你需要存储不重复的元素，并且需要快速查找时。
- **`multiset`**：当你需要存储可能重复的元素，并且需要有序遍历时。
- **`set`**：当你需要存储不重复的元素，并且需要有序遍历时。
- **`map`**：当你需要存储键值对，并且需要按键排序时。



```python
import copy

# 定义一个包含嵌套列表的原始列表
list1 = [1, 2, [3, 4]]

# 进行深拷贝
deep_list = copy.deepcopy(list1)

# 修改深拷贝中的嵌套列表
deep_list[2][0] = 'changed'

# 输出原始列表和深拷贝后的列表
print("list1:",list1)  # 输出不会改变
print("deep copied list:", deep_list) 

```

## **概括总结**

### 1.容器

#### 1.1 vector数组

```c++
vector<类型>变量名(长度, 初值)

头文件#include<vector>
vector<int>abc(10,1)   //长度为10，初值为1的整形数组
//vector的数据储存在堆空间中,不会爆栈
1.2 获取长度
.size() : 获取当前vector的长度

abc.size()   //获取数组abc的长度
//常与for结合,用于遍历数组
1.3 清空
.clear() : 清空vector

abc.clear()   //清空数组abc内的元素
1.4 判空
.empty() : 查询vector内有没有元素,返回布尔变量(true/flase)

abc.empty()   //查询数组abc是否为空
//常与if结合,作为判定条件
1.5 尾接 & 尾删
.push_back(元素) ：在vector尾部接一个元素,数组长度 +1
.pop_back() ：删除vector尾部的一个元素,数组长度 −1

abc.push_back(1)   //在数组abc尾部加上元素1
abc.pop_back()   //删除数组abc尾部的一个元素
1.6 front & back
.front() : 返回vector的第一个元素
.back() : 返回vector的最后一个元素//等同于stack里的top
总结 : 由于数组的大小必须是一个常量表达式,当题目要求数组的长度非常大时
(如n=10000),a[10010]浪费内存会导致MLE,这时就要用vector<int>(n+10)
```

#### 2.1 栈stack

```c++
头文件#include<stack>
stack<int>abc;   //构建栈stack
abc.push(1);   //进栈(添加)
abc.push(2);
abc.top();   //取栈顶,这里是2,因为栈是先进后出
abc.pop();   //出栈(删除)
abc.size();   //获取长度
abc.empty();   //查询栈stack能有没有元素
注意
1>栈stack没有clear()
2>栈 : 先进后出
总结 : 不能直接访问内部元素，剩下的和vector差不多
```

#### 3.1 队列queue

**头文件#include<queue>**
**注意**
**1>队列queuq没有clear()**
**总结 : 先进先出的栈,剩下的和vector差不多**

#### 4.1 优先队列priority_queue

```c++
优先队列是在正常队列的基础上加了优先级,每次从优先队列中取出的元素都是队列中优先级最大的一个

priority_queue<类型,容器,比较器>变量名   //容器默认为vector,比较器默认为less
头文件#include<queue>
优先级
大顶堆 : priority_queue<int>abc   //从大到小排序
小顶堆 : priority_queue<int,vector<int>,greater<int>>abc   //从小到大排序
abc.push(元素)   //进堆
abc.pop()   //堆顶元素出堆
abc.top()   //访问堆顶元素
注意
1>优先队列只能通过.top()访问堆顶元素
2>堆中所有元素不可修改
3>优先队列没有clear()
```

#### 5.1 集合set

```c++
set<类型,比较器>变量名   //set中的元素不重复且有序
//比较器默认为less
头文件#include<set>
优先级
set<int>abc   //从小到大
set<int,greater<int>>abc   //从大到小
abc.insert(1)   //插入元素1
abc.erase(2)   //删除元素2
abc.find(1)   //查找元素1
abc.count(1)   //返回元素1的个数
abc.begin()  //返回第一个元素的地址
abc.end()   //返回最后一个元素再后面一个位置的地址
适用情形
元素去重 : {1,2,2,3} → {1,2,3}
维护顺序 : {3,1,2} → {1,2,3}
set只能用迭代器进行遍历
for (set<int>::iterator it = abc.begin(); it != abc.end(); ++it)
    cout << *it << endl;
注意
1>set不能用下标进行索引   //如abc[1]是错误的
2>set的迭代器取到的元素是只读的,不可修改其值
```

#### 6.1 映射map

```c++
头文件#include<map>
类似于数学里的映射函数
map<键类型,值类型,比较器>变量名

map<int, int> abc   // int->int 的映射(键从小到大)
map<int, int, greater<int>> abc   // int->int 的映射(键从大到小)
使用
abc[1]=2   //访问不存在的map变量,其初值默认为0
abc.find(2)   //查找键2
abc.earse(2)   //删除键2及其对应的值
abc.count(2)   //返回键2的个数
可使用迭代器进行遍历
for (map<int, int>::iterator it = abc.begin(); it != abc.end(); ++it)
   cout << it->first << ' ' << it->second << endl;
注意
1>键和值是一一对应的关系,一个键仅可以在映射中出现一次
2>键是有顺序的(默认从小到大)
```



#### 7.1 二元组 pair

```c++
头文件#include<utility>
pair<第一个值类型, 第二个值类型>abc
赋值 : pair<int,int>abc={1,2}
取值
取第一个值 ：abc.first   //这里是1
取第二个值 ：abc.second   //这里是2
注意
1>对pair使用sort排序默认会按照pair中第一个元素进行排序
```



### 2.常用函数

### 算法库

**头文件#include<algorithm>**

#### 1.1 swap()

**swap() : 交换两个变量的值**

**swap(变量a,变量b)**

#### 1.2 sort()

**sort() : 快速排序**

**sort(abc.begin(),abc.end())   //从小到大排序**
**//等同于 sort(a,a+n)**
**sort(abc.begin(),abc.end(),greater<int>())   //从大到小排序**
**//等同于 sort(a,a+n,greater<int>())**

#### 1.3 lower_bound() & upper_bound()

**lower_bound() : 寻找≥x的第一个元素的位置**
**upper_bound() : 寻找>x的第一个元素的位置**

**lower_bound(abc.begin(),abc.end(),x)   
//等同于lower_bound(a,a+n,x)**
**upper_bound 同理**
**函数返回的是迭代器，如何转成下标索引呢？减去头迭代器即**
**可,因为迭代器 - 迭代器=两个迭代器的距离**
**即 lower_bound(abc.begin(),abc.end(),x)-abc.begin()**

#### 1.4 reverse()

**reverse() : 翻转数组**

**reverse(abc.begin(),abc.end())**
**//等同于reverse(a,a+n)**
**reverse(abc.begin()+2,abc.begin()+n)   //翻转第2位到第n-1位**

#### 1.5 max() & min()

**max() : 返回最大值**
**min() : 返回最小值**

**max({a,b,c,d,e})   //小括号只能比较两个数,大括号可以比较多个数**
**min 同理**

#### 1.6 unique()

**unique() : 消除数组的重复相邻元素,数组长度不变，但是有效数据缩短,返回的是有效数据位置的结尾迭代器**

**实际使用**
**vector<int> abc{1, 2, 1, 4, 5, 4, 4};**
**sort(abc.begin(), abc.end());   //使重复元素相邻**
**arr.erase(unique(abc.begin(), abc.end()), abc.end());   //删除无效数据**

### 数学库

```c++
头文件#include<cmath>
abs(x)   //绝对值
exp(x)   //以e为底的指数函数
log(x)   //以e为底的对数函数
pow(底数，指数)   //幂函数
sqrt(x)   //开平方
ceil(x)   //上取整
floor(x)   //下取整
round(x)   //四舍五入
刷题总结

stack : 先出最后一个,用的比较少
queue : 先出第一个,用的最多
map : 不好用,不如自己直接定义类

把队列的第一个元素放到最后,以此循环队列
que.push(que.front())
que.pop
自定义sort函数从大到小比较学生成绩
struct student
{
    int sum;
    string name;
};
bool cmp (student a,student b)
{
    return a.sum>b.sum
}
sort (stu,stu+n,cmp);
//sort函数在cmp函数的返回值为真时,将其第一个元素放在前面
有些不要脸的题会要求末尾没有空格,这时就需要先输出空格
for (int i=0;i<n;i++)
    {
        if (i) cout<<" ";
        cout<<stu[i];
    }


```

