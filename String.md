## 字符串
 - [字符串简介](#字符串简介)
 - [字符串基本操作](#字符串基本操作)
 - [StringBuilder和StringBuffer](#StringBuilder和StringBuffer)
 - [例题](#例题)
    - [二进制求和](#二进制求和)
###  字符串简介
字符串实际上是一个 unicode 字符数组,字符串不可变。

### 字符串基本操作
- isEmpty()

    判断是否为空
- length()

    获取字符串长度
- substring()

    获取子字符串
- indexOf()

    查找字符，返回找到的索引位置，没有返回-1
- lastIndexOf()

    从后面查找字符串
- contains()

    判断字符串是否包含指定的字符序列,使用indexOf()实现
- startsWith()

    判断字符串是否以给定字符开头
- ensWith()

    判断字符串是否以给定字符串结尾,使用startsWith实现
- equals()

    判断字符串是否相等
- equalsIgnoreCase()

    判断字符串是都相等，忽略大小写
-  compareTo() 

    比较字符串大小
-  compareToIgnoreCase()

    比较字符串大小，忽略大写
- toUpperCase()

    转换为大写
- toLowerCase()

    转为小写
- concat()

    连接字符串
- replace()

    替换字符串
- trim()

    删除字符串开头和结尾的空格
- splie()

    分割字符串

### StringBuilder和StringBuffer
StringBuilder 和 StringBuffer 都继承了 AbstractStringBuilder , StringBuffer是线程安全的。

- StringBuffer append
```java
    @Override
    public synchronized StringBuffer append(String str) {
        toStringCache = null;
        super.append(str);
        return this;
    }
```

- StringBuilder append 
```java
    @Override
    public StringBuilder append(String str) {
        super.append(str);
        return this;
    }
```

### 例题
#### 二进制求和
- 问题

    给定两个二进制格式字符串，返回字符串之和，以二进制格式返回。
输入字符串不为空，且字符串只包含0和1

- 用例
```js
输入 a = "11", b = "1"
输出 "100"

输入: a = "1010", b = "1011"
输出a: "10101"
```

- 思路

    不要转成数字来计算，可能会出现内存溢出情况。从两个数的最低位开始累加，两个字符串的长度可能不一样，判断每一次累加是否需要进位，进位采用 右移一位实现 , >> 1。String 的 chatAt()饭后的结果是都应的 unicode  char 值，所以每一位的和需要减去 char  '0',

- 解法
```java
    public String addBinary(String a, String b) {
        if (null == a || a == "") {
            return b;
        }
        if (null == b || b == "") {
            return a;
        }

        int aIndex = a.length() - 1;
        int bIndex = b.length() - 1;
        int resultLength = a.length()>= b.length() ? a.length() : b.length();
        char[] result = new char[resultLength];
        int current = 0 ;
        int resultIndex = resultLength - 1;
        while (aIndex >= 0 || bIndex >= 0 ){
            int sum = current;
            if (aIndex >= 0 ){
               sum = sum + a.charAt(aIndex) - '0' ;
            }
            if (bIndex >= 0){
                sum = sum + b.charAt(bIndex) - '0';
            }
            current = sum >> 1 ;
            result[resultIndex] = (char) ((sum & 0x01) + '0');
            aIndex--;
            bIndex--;
            resultIndex--;
        }
        if (current > 0 ){
            return "1"+String.valueOf(result);
        }
        return String.valueOf(result);

    }
```


