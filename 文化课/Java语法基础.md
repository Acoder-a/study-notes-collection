# Java语法基础

## 数组

### **概念**

```java
public class Main{
    public static void main(String[] args){
        
        int[] a;//定义
        a=new int[10];//初始化长度为10的数组
        //定义+初始化
        int[] b=new int[10];
        double[] d=new double[20];
        char[] c=new char[30];
        
        String[] strs= new String[10];// null
        int[] f={0,1,2};
        char[] e={'a','b','x','c'};
        f=new int[10];//可重新赋值
        f[0]=5;
        System.out.println(f[0]);
    }
}
```

### 例题1:斐波那契数列

```java
import java.util.Scanner;

public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in)
        int n=sc.nextInt();
        int[] f=new int[n+1];
        f[0]=0;
        f[1]=1;
        for(int i=2;i<=n;i++)
            f[i]=f[i-1]+f[i-2];
        
        System.out.println(f[n]);
    }
}
```

### 二维数组

```java
import java.util.Scanner;
import java.util.Arrays;//引用API

public class Main{
    public static void main(String[] args){
        int [][] a={
          {1,2,3,4},
          {5,6,7,8},
          {9,10,11,12}
        };
        
    for(int i=0;i<4;i++)
        a[0][i]=0;
        
    for(int i=0;i<3;i++){
        for(int j=0;j<4;j++)
            System.out.printf("%d ",a[i][j]);
        System.out.println();
    
    } 
        System.out.println(a.length);//数组长度
    for(int i=0;i<3;i++)
        System.out.println(a[i].length);//数组某一维的长度    
 
    }
}
```

### 常用API

```java
import java.util.Scanner;
import java.util.Arrays;//引用API

public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
    int n=sc.nextInt();
    int[] q = new int[n];
    for(int i=0;i<n;i++)
        q[i]=sc.nextInt();
        
    Arrays.sort(q);//对数组进行排序
    
    System.out.println(Arrays.toString(q));//将数组转换为字符串输出
    
         int [][] e={
        {4,2,1,0},
        {1,2,3,4},
        {8,6,4,1}
    };
    
    Arrays.sort(e,(x,y)->{//逆序
        return y[0]-x[0];
    });
 System.out.println(Arrays.deepToString(e));//多维数组格式化输出
        
        
        int[] f = new int[10];
        
        Arrays.fill(f,-1);//只能初始化一维数组
        
        System.out.println(Arrays.toString(f));

    }
}
```

## 字符串

### 字符与整数的关系

```java
// A~Z 65~90  a~z 97~122 0~9 48~57
import java.util.Scanner;

public class Main{
    public static void main(String[] args){
        char c='a';
        System.out.println((int)c);
        
        int a=66;
        System.out.println((char)a); 
        
        int e='a'-'C';
        System.out.println(e);
    }
}
```

### 字符串常见操作

```java
// A~Z 65~90  a~z 97~122 0~9 48~57
import java.util.Scanner;
import java.util.Arrays;

public class Main{
    public static void main(String[] args){
        String a="Hello orld";
        String b="My nameW is ";
        String x=b;//赋值
        x = b+"abc";
        System.out.println(x);
        
        String d="My age is "+18+true;
        System.out.println(d);
        
        String str = String.format("My age is %d",18);//讲一段内容格式化输出到字符串里
        System.out.println(str);
        
        String money_str="123.45";//字符串转double类型
        double money1=Double.parseDouble(money_str);
        System.out.println(money1);
        
        String money="123";//字符串转整数
        int money2 =Integer.parseInt(money);
        System.out.println(money2);
        
        int f=123;//整数转换为字符串  方式1
        String f_str=""+f;
        //方式2
        String f_str1=f.toString();
        
        //访问(不能下标访问)
        String str1="Hello World";
        for(int i=0;i<str.length();i++)
            System.out.println(str1.charAt(i));
        
        //分割字符串
        String str ="Hello World yqz";
        String[] strs=str.split(" ");
        System.out.println(Arrays.toString(strs));
        //查找，找不到返回-1（第一次出现的位置）
        System.out.println(str.indexOf('l'));//找字符
        System.out.println(str.indexOf("or"));//找字符串
            
        
        String str3 ="Hello World yqz";
        System.out.println(str3.substring(1,3));//左闭右开
        //将字符串转换为一个字符数组可以更加方便的遍历一个字符串
        char[] cs=str3.toCharArray();
        for(char c : cs)
            System.out.print(c);
        
        
        String c="Hello World";
        StringBuilder sb = new StringBuilder(c);//创建对象
        sb.reverse();
        c = sb.toString();
        System.out.println(c);
        
    }
}
```

## 函数

### 函数调用完成的两项工作是：

**1、用实参初始化对应的形参，**

**2、将控制权转移给被调用的函数。**

### 形参与实参：

**实参是形参的初值，第一个实参初始化第一个形参，第二个实参初始化第二个形参，以此类推，形参和实参类型和个数必须匹配。**

### **例1**

```java
import java.util.Scanner;
import java.util.Arrays;

public class Main{
    private static int fact(int val){
        int res=1;
        for(int i=1;i<=val;i++)
            res*=i;
        return res;
    }
    //返回数组
    private static int[] newArray(){
        int[] a={1,2,3,4,5,6};
        return a;
    }
    
    public static void main(String[] args){
        int res = fact(5);
        System.out.printf("5! is %d",res);
        System.out.println();
        
        int[] x=newArray();
        System.out.println(Arrays.toString(x));
        
    }
}
```

### 值传递

**八大基本数据类型和String类型等采用值传递。**

**将实参的初始值拷贝给形参。此时，对形参的改动不会影响实参的初始值。**

```java
import java.util.Arrays;

public class Main{
    //值传递  形参的值的改变是不会影响实参的
    private static void f(int x){
        x=5;
    }
    
    public static void main(String[] args){
        int x=10;
        f(x);
        System.out.println(x);
        
    }
}
```

### 引用传递

**除String以外的数据类型的对象，例如数组、StringBuilder等采用引用传递。**

**将实参的引用（地址）传给形参，通过引用找到变量的真正地址，然后对地址中的值修改。所以此时对形参的修改会影响实参的初始值。**

```java
import java.util.Arrays;

public class Main {
    private static void f1(int[] a) {
        for (int i = 0, j = a.length - 1; i < j; i ++, j -- ) {
            int t = a[i];
            a[i] = a[j];
            a[j] = t;
        }
    }

    private static void f2(StringBuilder sb) {
        sb.append("Hello World");
    }
 
    public static void main(String[] args) {
        int[] a = {1, 2, 3, 4, 5};
        f1(a);
        System.out.println(Arrays.toString(a));

        StringBuilder sb = new StringBuilder("");
        f2(sb);
        System.out.println(sb);
    }
}
```

### 交换

```java
//无法正常交换
import java.util.Arrays;

public class Main{
    private static void swap(int x,int y){
        if(x==y)
            return;
        
        int t=x;
            x=y;
            y=t;
    }
    
    public static void main(String[] args){
        int x=10,y=3;
        swap(x,y);
        System.out.println(x);
        System.out.println(y);
    }
}
//无法交换
import java.util.Arrays;

public class Main{
    private static void swap(Integer a,Integer b){
        
        Integer t=a;
            a=b;
            b=t;
    }
    
    public static void main(String[] args){
        Integer a=3,b=4;
        
        swap(a,b);
        System.out.println(a);
        System.out.println(b);
    }
}


//正常交换
import java.util.Arrays;

public class Main{
    private static void swap(int[] a){
        if(a[0]==a[1])
            return;
        
        int t=a[0];
            a[0]=a[1];
            a[1]=t;
    }
    
    public static void main(String[] args){
        int[] a={1,2};
        swap(a);
        System.out.println(a[0]);
        System.out.println(a[1]);
    }
}
```

### 排列习题

```java
//
import java.util.Scanner;
import java.io.BufferedWriter;
import java.io.OutputStreamWriter;

public class Main {
    private static int[] path;
    private static boolean[] st;
    private static int n;
    private static BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(System.out));

    private static void dfs(int u) throws Exception {
        if (u == n) {
            for (int i = 0; i < n; i ++ )
                bw.write(path[i] + 1 + " ");
            bw.write("\n");
        } else {
            for (int i = 0; i < n; i ++ )
                if (!st[i]) {
                    path[u] = i;
                    st[i] = true;
                    dfs(u + 1);
                    st[i] = false;  // 恢复现场
                }
        }
    }

    public static void main(String[] args) throws Exception {
        Scanner sc = new Scanner(System.in);
        n = sc.nextInt();
        path = new int[n];
        st = new boolean[n];

        dfs(0);

        bw.flush();
    }
}

```

## 常用容器

**只有栈没有接口只有实现**

### List

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

public class Main {
    public static void main(String[] args){
        List<Integer> list = new ArrayList<>();
        
        list.add(1);//列表后面添加元素
        list.add(2);
        list.add(9);
        
       // list.clear();//清空
        
        System.out.println(list);
        
        System.out.println(list.size());//返回长度
        System.out.println(list.isEmpty());//判断是否为空
        //访问每个元素 两种方式
//        for (int i=0;i<list.size();i++)
//            System.out.println(list.get(i));
        for (Integer integer : list) System.out.println(integer);
        
        for (int i=0;i<list.size();i++)
                System.out.println(list.set(i,list.get(i)+1));//每个值加上一个数

        System.out.println(list);
    }
}

```

### Stack

```java
import java.util.Stack;

public class Main {
    public static void main(String[] args){
        Stack<Integer> stk = new Stack<>();//Stack<对象类型>
        //入栈
        stk.push(1);
        stk.push(2);
        stk.push(10);

        //弹出并且返回栈顶元素
        System.out.println(stk.pop());
        //返回栈顶
        System.out.println(stk.peek());
        //返回长度
        System.out.println(stk.size());
        //清空
        stk.clear();
        //判断是否为空
        System.out.println(stk.empty());
    }
}

```

### Queue

```java
//import java.util.LinkedList;
//import java.util.Queue;
import java.util.*;//引入util所有的

public class Main {
    public static void main(String[] args){
        Queue<Integer> q = new LinkedList<>();

        //插入
        q.add(1);
        q.add(2);
        q.add(10);
        //删除并且返回队头
        System.out.println(q.remove());
        //返回队头
        System.out.println(q.peek());
        q.clear();
        System.out.println(q.isEmpty());
    }
}

```

### PriorityQueue

```java
//import java.util.LinkedList;
//import java.util.Queue;
import java.util.*;//引入util所有的

public class Main {
    public static void main(String[] args){
        //优先队列 默认小根堆
        Queue<Integer> q = new PriorityQueue<>();
        q.add(21);
        q.add(4);
        q.add(9);
        q.add(0);

        q.remove();
        System.out.println(q.peek());

        //定义一个大根堆
        Queue<Integer> qu = new PriorityQueue<>(Collections.reverseOrder());
        qu.add(21);
        qu.add(4);
        qu.add(9);
        qu.add(0);

        while(!qu.isEmpty()) {
            System.out.println(qu.remove());
        }
        System.out.println();
        while(q.size()>0)
            System.out.println(q.remove());
    }
}

```

### Set

```java
//import java.util.LinkedList;
//import java.util.Queue;
import java.util.*;//引入util所有的

public class Main {
    public static void main(String[] args) {
        Set<Integer> setA = new HashSet<>();//无序
        setA.add(1);
        setA.add(2);
        setA.add(3);
        setA.add(4);

        setA.remove(2);
        //判断一个数是否存在
        System.out.println(setA.contains(2));
        System.out.println(setA.contains(3));

        //遍历
        for(int x:setA)
            System.out.println(x);

        TreeSet<Integer> setB = new TreeSet<>();//这样基于平衡树是有序的
        setB.add(123);
        setB.add(321);
        setB.add(21);
        //大于某个数的最小值
        System.out.println(setB.ceiling(122));
    }
}

```

### Map

```java
//import java.util.LinkedList;
//import java.util.Queue;
import java.util.*;//引入util所有的

public class Main {
    public static void main(String[] args) {
      Map<String, Integer> map = new HashMap<>();//维护映射关系
      map.put("123",2);
      map.put("321",3);
      map.put("21",10);

      System.out.println(map.get("123"));
      //判断是否存在
      System.out.println(map.containsKey("1234"));
      System.out.println(map.size());
     // map.clear();
      System.out.println(map.isEmpty());
      //遍历
      for(Map.Entry<String,Integer> entry: map.entrySet())
          System.out.printf("%s %d\n",entry.getKey(),entry.getValue());

      System.out.println();

      TreeMap<String, Integer> mapA = new TreeMap<>();//维护映射关系(有序)
        mapA.put("123",2);
        mapA.put("321",3);
        mapA.put("21",10);
        for(Map.Entry<String,Integer> entry: mapA.entrySet())
            System.out.printf("%s %d\n",entry.getKey(),entry.getValue());

        TreeMap<Integer, Integer> mapB = new TreeMap<>();//维护映射关系(有序)
        mapB.put(123,2);
        mapB.put(321,3);
        mapB.put(21,10);
        //大于等于的最小值(不存在返回null)
        Map.Entry<Integer, Integer> up = mapB.ceilingEntry(121);
        System.out.println(up.getKey());
        System.out.println(up.getValue());
        System.out.println(up.getClass());
        System.out.println(up);
        //小于等于的最大值
        Map.Entry<Integer, Integer> down = mapB.floorEntry(121);
        System.out.println(down);
    }
}

```

# 课堂笔记

## 第一课

```java 
public class Main {
	    public static void main(String[] args) {
	        int a=10;
	        byte b1=10;
	        byte b2=4;
	        //一共两个方面byte b3=b1+b2;
	        //类型已经转成int了
	        //b1 b2是变量程序运行中Java无法判断里面具体的值
	        byte b4=3+4;//Java有常量优化机制，编译的时候将3和4的结果赋值到了b4
	        byte b5=3;
	        b5++;
	        //取低八位
	    	byte b6=(byte)(126+4);//补码相运算130补码减1取反十进制为-126
	    	byte b7=(byte)300;
	        
	    	System.out.println(b4);
	    	System.out.println(b5);
	    	System.out.println(b6);
	    	System.out.println(b7);
	    }
}

```



```mermaid
flowchart TD
    A((开始)) --> B[传输数据等共享介质]
    B --> C[分类细分]
    C --> D{按传输格式}
    D --> E[串行总线]
    D --> F[并行总线]
    C --> G{按功能}
    G --> H[片内总线]
    G --> I[系统总线]
    I --> J[数据总线]
    I --> K[地址总线]
    I --> L[控制总线]
    G --> M[通信总线]
    C --> N{按时序方式}
    N --> O[同步总线]
    N --> P[异步总线]
    N --> Q[半同步总线]
    N --> R[分离式总线]
    C --> S[判优实现]
    S --> T{判优方式}
    T --> U[集中式]
    U --> V{集中方式细分}
    V --> W[链式查询结构简易饥饿]
    V --> X[计数查询优先级可变]
    V --> Y[独立请求响应快]
    T --> Z[分布式]
    E --> AA((结束))
    F --> AA
    H --> AA
    J --> AA
    K --> AA
    L --> AA
    M --> AA
    O --> AA
    P --> AA
    Q --> AA
    R --> AA
    W --> AA
    X --> AA
    Y --> AA
    Z --> AA
```

