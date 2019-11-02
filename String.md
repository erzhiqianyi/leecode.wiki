## 字符串
 - [字符串简介](#字符串简介)
 - [字符串基本操作](#字符串基本操作)
 - [StringBuilder和StringBuffer](#StringBuilder和StringBuffer)
 - [例题](#例题)
    - [67二进制求和](#67二进制求和)
    - [28实现字符串查找](#28实现字符串查找)
    - [14查找最长公共前缀](#14查找最长公共前缀)
    - [344反转字符串](#344反转字符串)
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
#### 67二进制求和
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

#### 28实现字符串查找
- 问题

实现字符串查找功能

- 用例
```js
输入: haystack = "hello", needle = "ll"
输出: 2
```

```js
输入: haystack = "hello", needle = "ll"
输出: 2
```


- 思路

参考 [kmp算法](https://zh.wikipedia.org/wiki/%E5%85%8B%E5%8A%AA%E6%96%AF-%E8%8E%AB%E9%87%8C%E6%96%AF-%E6%99%AE%E6%8B%89%E7%89%B9%E7%AE%97%E6%B3%95)或java内置 ```indexOf```实现

- 解法
```java
    public int strStr(String haystack, String needle) {
        if (null == haystack || null == needle) {
            return -1;
        }
        if (needle.length() == 0) {
            return 0;
        }

        char[] target = needle.toCharArray();
        char[] source = haystack.toCharArray();
        char first = target[0];

        int targetCount = target.length;
        int max = source.length - target.length;
        for (int i = 0; i <= max; i++) {
            /* 查找第一个匹配的字符串 */
            if (source[i] != first) {
                while (++i <= max && source[i] != first) ;
            }

            /* 找到第一个后，查找剩下是否匹配 */
            if (i <= max) {
                int j = i + 1;
                int end = j + targetCount - 1;
                for (int k = 1; j < end && source[j]
                        == target[k]; j++, k++)
                    ;

                if (j == end) {
                    /* 匹配到整个字符串 */
                    return i;
                }
            }
        }
        return -1;
    }
```

#### 14查找最长公共前缀
- 问题

查找一组字符串的最长公共前缀。如果没有公共前缀，返回""


- 用例
```js
输入: ["flower","flow","flight"]
输出: "fl"
```

```js
输入: ["dog","racecar","car"] 
输出: ""
```

- 思路

参考 [leecode题解](https://leetcode-cn.com/problems/longest-common-prefix/solution/zui-chang-gong-gong-qian-zhui-by-leetcode/)

- 解答
```java
    public String longestCommonPrefix(String[] strs) {
        if (null == strs || strs.length == 0) {
            return "";
        }

        String prefix = strs[0];
        for (int i = 1; i < strs.length; i++) {
            while (!strs[i].startsWith(prefix)) {
                prefix = prefix.substring(0, prefix.length() - 1);
                if (prefix.length() == 0) {
                    return "";
                }
            }
        }
        return prefix;
    }

```

#### 344反转字符串
- 问题

反转字符串，字符串为字符数组形式，空间复杂度为 O(1)。所有输入都是 ascii 字符

- 用例
```js
输入: ["h","e","l","l","o"]
输出: ["o","l","l","e","h"]
```

```js
输入: ["H","a","n","n","a","h"]
输出: ["h","a","n","n","a","H"]
```

- 思路

使用双指针，从两头开始遍历，交换元素，避免开辟额外空间
- 解答
```java
    public void reverseString(char[] s) {
        if (null == s || s.length == 0) {
            return;
        }
        int i = 0;
        int j = s.length - 1;
        while (i < j) {
            swap(s, i, j);
            i++;
            j--;
        }
    }

    private void swap(char[] s, int i, int j) {
        char temp = s[i];
        s[i] = s[j];
        s[j] = temp;
    }
```