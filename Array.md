# 数组
- [数组](#数组)
    - [数组简介](#数组简介)
    - [数组基本操作](#数组基本操作)
    - [Arrays操作](#Arrays操作)
    - [动态数组](#动态数组)
    - [双指针技巧](#双指针技巧)
    - [例题](#例题)
        - [724寻找数组的中心索引](#724寻找数组的中心索引)
        - [747至少是其他数字两倍的最大数](#747至少是其他数字两倍的最大数)
        - [66加一](#66加一)
        - [498对角线遍历](#498对角线遍历)
        - [54螺旋矩阵](#54螺旋矩阵)
        - [118杨辉三角](#118杨辉三角)
        - [561数组拆分](#561数组拆分)
        - [167两数之和 II - 输入有序数组](#167两数之和II-输入有序数组)
        - [27移除元素](#27移除元素)
        - [485最大连续1的个数](#485最大连续1的个数)
        - [209长度最小的子数组](#209长度最小的子数组)
        - [189旋转数组](#189旋转数组)
        - [119杨辉三角 II](119杨辉三角II)

        
## 数组
### 数组简介
是由相同类型的元素（element）的集合所组成的数据结构，分配一块连续的内存来存储。利用元素的索引（index）可以计算出该元素对应的存储地址。

### 数组特点
- 随机存取
### 数组基本操作
```java
 public static void main(String[] args) {
        // 1. Initialize
        int[] a0 = new int[5];
        int[] a1 = {1, 2, 3};
        // 2. Get Length
        System.out.println("The size of a1 is: " + a1.length);
        // 3. Access Element
        System.out.println("The first element is: " + a1[0]);
        // 4. Iterate all Elements
        System.out.print("[Version 1] The contents of a1 are:");
        for (int i = 0; i < a1.length; ++i) {
            System.out.print(" " + a1[i]);
        }
        System.out.println();
        System.out.print("[Version 2] The contents of a1 are:");
        for (int item : a1) {
            System.out.print(" " + item);
        }
        System.out.println();
        // 5. Modify Element
        a1[0] = 4;
        System.out.println(a1[0]);

    }
```

#### Arrays操作
- toString
- sort(排序)
- search(查找)
- asList(转换成List)
转换后的List不支持add和delete操作。
- fill(填充数据)
- copyOf(复制)
- equals(判断是否相等)

### 动态数组
数组大小固定，动态数组大小可变，java中ArrayList是动态数组。
ArrayList内部基于数组实现，初始化时可以指定大小，或者使用默认大小。
```java
    /**
     * Shared empty array instance used for default sized empty instances. We
     * distinguish this from EMPTY_ELEMENTDATA to know how much to inflate when
     * first element is added.
     */
    private static final Object[] DEFAULTCAPACITY_EMPTY_ELEMENTDATA = {};

 
  /**
     * Constructs an empty list with an initial capacity of ten.
     */
    public ArrayList() {
        this.elementData = DEFAULTCAPACITY_EMPTY_ELEMENTDATA;
    }
```
容量不够时，会先进行扩容，再添加数据。
```java
    /**
     * Appends the specified element to the end of this list.
     *
     * @param e element to be appended to this list
     * @return <tt>true</tt> (as specified by {@link Collection#add})
     */
    public boolean add(E e) {
        ensureCapacityInternal(size + 1);  // Increments modCount!!
        elementData[size++] = e;
        return true;
    }

        /**
     * Increases the capacity to ensure that it can hold at least the
     * number of elements specified by the minimum capacity argument.
     *
     * @param minCapacity the desired minimum capacity
     */
    private void grow(int minCapacity) {
        // overflow-conscious code
        int oldCapacity = elementData.length;
        int newCapacity = oldCapacity + (oldCapacity >> 1);
        if (newCapacity - minCapacity < 0)
            newCapacity = minCapacity;
        if (newCapacity - MAX_ARRAY_SIZE > 0)
            newCapacity = hugeCapacity(minCapacity);
        // minCapacity is usually close to size, so this is a win:
        elementData = Arrays.copyOf(elementData, newCapacity);
    }

```

### 双指针技巧
- 同时使用两个指针进行迭代，从两端向中间迭代
- 同时有一个慢指针和一个快指针,并确定两个指针的移动策略。
### 例题
#### 724寻找数组的中心索引
- 问题
给定一个整数类型的数组 nums，请编写一个能够返回数组“中心索引”的方法。

数组"中心索引"定义：数组中心索引的左侧所有元素相加的和等于右侧所有元素相加的和。

如果数组不存在中心索引，返回 -1。如果数组有多个中心索引，返回最靠近左边的那一个。
- 用例
```js
输入: 
nums = [1, 7, 3, 6, 5, 6]
输出: 3
解释: 
索引3 (nums[3] = 6) 的左侧数之和(1 + 7 + 3 = 11)，与右侧数之和(5 + 6 = 11)相等。
同时, 3 也是第一个符合要求的中心索引。
```

```js
输入: 
nums = [1, 2, 3]
输出: -1
解释: 
数组中不存在满足此条件的中心索引。
```

- 思路
左边元素总和+右边元素总和=总和-当前位置元素值。
数组中要减少循环次数，使用中间变量存储相应数据状态。
- 解答
```java
    public int pivotIndex(int[] nums) {
        int sum = 0;
        int length = nums.length;
        for (int i = 0; i < length; i++) {
            sum = sum + nums[i];
        }

        int left = 0;
        for (int i = 0; i < length; i++) {
            if (i == 0) {
                left = 0;
            } else {
                left = left + nums[i - 1];
            }
            int current = nums[i];
            int total = sum - current;
            int right = total - left;
            if (left == right) {
                return i;
            }
        }
        return -1;
    }

```

### [747]至少是其他数字两倍的最大数
- 问题
给定一个整数类型的数组 nums，总有一个最大的数找到数组中最大的数，且最大数至少是其他数的两倍,如果这个数存在，返回数的索引，否在返回-1。
- 用例
```js
输入: 
nums = [3, 6, 1, 0]
输出: 1
解释:
6 是最大的数，而且6大于等于其他数的两倍,
6 == 3 *2 
6 > 1 * 2 
6 > 0 * 2
6的索引是1，返回1。
```

```js
输入: 
nums = [1, 2, 3, 4]
输出: -1
解释: 
4 是最大数，4小于3*2 ，不满足条件，返回-1
```

- 思路
遍历一次，找到最大的和第二大的数据，判第二大的数的两倍是否大于最大的数
- 解答
```java
    public int dominantIndex(int[] nums) {
        int maxIndex = 0;
        int maxNum = 0;
        int secondMaxNum = 0;
        int length = nums.length;
        for (int i = 0; i < length; i++) {
            int current = nums[i];
            if (current >= maxNum) {
                secondMaxNum = maxNum;
                maxNum = current;
                maxIndex = i;
            } else {
                if (current >= secondMaxNum) {
                    secondMaxNum = current;
                }
            }
        }

        if (maxNum >= 2 *  secondMaxNum ) {
            return maxIndex;
        } else {
            return -1;
        }
    }
```

### 66加一
- 问题
给定一个非空整形数组 nums，数组连起来可以表示成一个非负整数,将这个非负整数加1,然后以数组的形式返回.
- 用例
```js
输入: 
nums = [1,2,3]
输出: [1,2,4]
解释:
数组表示的整数为 123, 123+1 = 124,所以返回 [1,2,4]
```

```js
输入: 
nums = [4, 3, 1, 1]
输出: [4,3,2,2]
解释: 
数组表示的整数为 4311,4311+1 = 4322,所以返回 [4,3,2,2]
```
```js
输入: 
nums = [9]
输出: [1,0]
解释: 
数组表示的整数为9 ,9+1 = 10 ,所以返回[1,0]
```

- 思路
不需要将数组转成整数再加1,然后再将结果转成数组,整数类型可能会超过最大整数,从最后一位开始加一,如果有进位,再往前进行进位操作.
- 解答
```java
    public int[] plusOne(int[] digits) {
        int length = digits.length;
        int lastIndex = length - 1;
        int lastNum = digits[lastIndex];
        int plusOne = lastNum + 1;
        if (plusOne < 10) {
            digits[lastIndex] = plusOne;
            return digits;
        }

        while (plusOne == 10 && lastIndex >= 0) {
            digits[lastIndex] = 0;
            lastIndex = lastIndex - 1;
            if (lastIndex >= 0) {
                plusOne = digits[lastIndex] + 1;
                digits[lastIndex] = plusOne;
            }
        }
        if (lastIndex == -1) {
            int[] newDigits = new int[length + 1];
            newDigits[0] = 1;
            return newDigits;
        } else {
            return digits;
        }

    }
```

### 498对角线遍历
- 问题
给定一个m * n 的二维数据组 martix ,m 行，n列，返回下图遍历后的数组。
![](https://github.com/erzhiqianyi/leecode/blob/master/image/diagonalOrder.png?raw=true)

- 用例
```js
[
 [ 1, 2, 3 ],
 [ 4, 5, 6 ],
 [ 7, 8, 9 ]
]
```
输出 
```
[1,2,4,7,5,3,6,8,9]
```

- 思路
遍历为层次遍历，遍历层数=横坐标+纵坐标，奇数层向下找对角线，偶数层向上找对角线，碰到边界，转向下一层。

- 解答
```java
    public int[] findDiagonalOrder(int[][] matrix) {
        if (null == matrix || matrix.length == 0) {
            return new int[0];
        }
        int m = matrix.length;
        int n = matrix[0].length;
        int[] diagonalOrder = new int[m * n];
        int x = 0;
        int y = 0;
        for (int i = 0; i < diagonalOrder.length; i++) {
            diagonalOrder[i] = matrix[x][y];
            System.out.println(x + " , " + y);
            //遍历层次,奇数向下，偶数向上
            if ((x + y) % 2 == 0) {
                if (y == n - 1) {
                    //右侧到达边界，转向下一层，准备向下遍历
                    x++;
                } else if (x == 0) {
                    //上侧到达边界，转向下一层，准备向下遍历
                    y++;
                } else {
                    //对角线，向上移动
                    x--;
                    y++;
                }
            } else {
                if (x == m - 1) {
                    //下侧到达边界，转向下一层，准备向上遍历
                    y++;
                } else if (y == 0) {
                    //左侧到达边界，转向下一层，准备向上遍历
                    x++;
                } else {
                    //对角线，向下移动
                    x++;
                    y--;
                }

            }
        }
        return diagonalOrder;
    }
```


### 54螺旋矩阵
- 问题
给定一个m * n 的二维数据组 martix ,m 行，n列，返回螺旋遍历后的结果。

- 用例
```js
[
 [ 1, 2, 3 ],
 [ 4, 5, 6 ],
 [ 7, 8, 9 ]
]
```
输出
```js
[1,2,3,6,9,8,7,4,5]
```
```js
[
  [1, 2, 3, 4],
  [5, 6, 7, 8],
  [9,10,11,12]
]
```
```js
[1,2,3,4,8,12,11,10,9,5,6,7]
```
- 思路
遍历为层次遍历，每一圈的起点横纵坐标相等，横坐标等于圈数-1，遍历方向为左->下->右->上->下一圈。
- 解答
```java
    public int[] spiralOrder(int[][] matrix) {
        if (null == matrix || matrix.length == 0 ){
            List<Integer> a
                     =new ArrayList<Integer>();
            return new int[0];
        }
        int m = matrix.length;

        int n = matrix[0].length;
        int length = m * n;
        int[] spiralOrder = new int[length];
        int x = 0;
        int y = 0;
        int floor = 1;
        for (int i = 0; i < length; i++) {
            spiralOrder[i] = matrix[x][y];
            if (x == floor - 1 && y < n - floor) {
                //左
                y++;
            } else if (x == floor - 1 && y == n - floor) {
                //转折,向下
                x++;
            } else if (x < m - floor && y == n - floor) {
                //下
                x++;
            } else if (x == m - floor && y == n - floor) {
                //转折，向右
                y--;
            } else if (x == m - floor && y > floor - 1) {
                //右
                y--;
            } else if (x == m - floor && y == floor - 1) {
                //转折，向上
                x--;
            } else if (x > floor - 1 && y == floor - 1) {
                if (x == floor && y == floor - 1) {
                    //下一圈
                    y++;
                    floor++;
                } else {
                    //向上
                    x--;
                }
            }
        }
        return spiralOrder;

    }
```

### 118杨辉三角
- 问题
给定一个非负整数，生成对应的杨辉三角。
![](https://github.com/erzhiqianyi/leecode/blob/master/image/PascalTriangleAnimated2.gif?raw=true)

- 用例
```js
5
```
输出
```js
[
     [1],
    [1,1],
   [1,2,1],
  [1,3,3,1],
 [1,4,6,4,1]
]
```
- 思路
根据动图可以得出每一行的第i个数=上一行的 (i-1) + 上一行的i,为避免重复从上一行取值,可以保存上一行的值。
- 解法
```java
    public List<List<Integer>> generate(int numRows) {
        List<List<Integer>> pascalTriangle = new ArrayList<>(numRows);
        List<Integer> lastRow = null;
        for (int i = 0; i < numRows; i++) {
            List<Integer> row = new ArrayList<>(i + 1);
            row.add(1);
            for (int j = 1; j < i ; j++){
                row.add(lastRow.get(j-1)+lastRow.get(j));
            }
            if (i != 0) {
                row.add(1);
            }
            lastRow = row;
            pascalTriangle.add(row);
        }

        return pascalTriangle;

    }
```

### 561数组拆分
- 问题
给定一个长度为2n的数组，将数组分成n对，比如(a1, b1), (a2, b2), ..., (an, bn) ，使得从1 到 n 的 min(ai, bi) 总和最大。即每一对取最小值，使最小值的总和最大。

- 用例
```js
输入: [1,1,2,2]
输出: 3
```
数组可分成2对,(1,1)和(2，2),(1,2)和(1,2),第一组每一对取最小值为1+2=3,第二组每一对取最小值为1+1=2,3大于2，所以输出3。要使每一对的最小值的总和最大，分对时，两个数字相差要最小，这样总和才会最大。

- 思路
先将数字按小到大排序，2个一对，这样每对两个数字相差最小。取每对的第一个数字算总和，得到最大的总和。
- 解法
```java
    public int arrayPairSum(int[] nums) {
        if (null == nums || nums.length == 0) {
            return 0;
        }
        Arrays.sort(nums);
        int sum = 0;
        for (int i = 0; i < nums.length; i = i + 2) {
            sum = sum + nums[i];
        }
        return sum;
    }

```

### 167两数之和II-输入有序数组

- 问题
给定一个升序排序的数组，再给定一个目标数字，再数组中找到两个数，这两个数的和恰好等于给定的数据。
返回这两个值的下标值 index1 和 index2，其中 index1 必须小于 index2。

说明:
   - 返回的下标值（index1 和 index2）不是从零开始的。
   - 你可以假设每个输入只对应唯一的答案，而且你不可以重复使用相同的元素。
- 用例
```js
输入: numbers = [2, 7, 11, 15], target = 9
输出: [1,2]
解释: 给定的数字为9，2+7等于9，2的索引为0，7的索引为2，由于不是从0开始，所以要加上1。最后返回结果为[1,2]
```

- 思路
充分利用数组有序的条件,使用双指针从头部和尾部同时进行遍历。如果头部+尾部>目标，则尾部递减，如果头部+尾部<目标，则头部递增，直到相等。
- 解法
```java
        int[] result = new int[2];
        if (null == numbers) {
            return result;
        }
        int i = 0;
        int j = numbers.length - 1;
        while (i < j) {
            if (numbers[i] <= target) {
                if (numbers[i] + numbers[j] > target) {
                    j--;
                } else if (numbers[i] + numbers[j] < target) {
                    i++;
                } else {
                    result[0] = i+1;
                    result[1] = j+1;
                    return result;
                }
            }else {
                return result;
            }
        }
        return result;
    }
```

### 27移除元素

- 问题
给定一个数组和一个值，原地删除该值的所有实例并返回新的长度。

不要使用额外的数组空间，你必须在原地修改输入数组并在使用 O(1) 额外空间的条件下完成。

元素的顺序可以改变。你不需要考虑数组中超出新长度后面的元素。

- 用例
```js
输入: nums = [3,2,2,3], val = 3
输出: 2,nums中的前两个元素均为2。
```

- 思路

使用两个指针：一个仍然用于迭代，而第二个指针总是指向下一次添加的位置。 一个快指针 i 和一个慢指针 k 。i 每次移动一步，而 k 只在添加新的被需要的值时才移动一步。
- 解法
```java
    public int removeElement(int[] nums, int val) {
        int k = 0;
        for (int i = 0; i < nums.length; i++) {
            int indexValue = nums[i];
            if (indexValue != val) {
                nums[k] = nums[i];
                k++;
            }
        }
        return k;
    }
```


### 485最大连续1的个数
- 问题
给定一个二进制数组，计算数组中最大连续1的个数。

- 用例
```js
输入: nums = [1,1,0,1,1,1]
输出: 3
```

说明：

输入的数组只包含 0 和1。
输入数组的长度是正整数，且不超过 10,000。

- 思路

使用两个指针：一个仍然用于迭代，一个用于判断数字是否为1，为1的时候才加。碰到0的时候归零。要查找最大的，还有变量，来存储最大的连续值，判断新的连续值是否最大

- 解法
```java
    public int findMaxConsecutiveOnes(int[] nums) {
        if (null == nums){
            return 0;
        }
        int count = 0;
        int max = 0 ;
        for (int i = 0; i < nums.length; i++) {
            if (nums[i] == 1){
                count++;
            }else {
                if(count > max){
                    max = count;
                }
                count = 0 ;
            }
        }

        max = count > max ? count : max;
        return max;
    }
```

#### 209长度最小的子数组
- 问题
给定一个含有 n 个正整数的数组和一个正整数 s ，找出该数组中满足其和 ≥ s 的长度最小的连续子数组。如果不存在符合条件的连续子数组，返回 0。

- 用例
```js
输入: s = 7, nums = [2,3,1,2,4,3]
输出: 2
解释: 子数组 [4,3] 是该条件下的长度最小的连续子数组。
```

- 思路
使用双指针方案，先找出总和超过s的数组，再按数组的索引，从小到大去掉一些元素，使元素和逼近s，并保持元素和大于等于s。这个时候，通过一左一右两个指针（索引）就可以计算出最小连续数组的长度。

- 解法
```java
    public int minSubArrayLen(int s, int[] nums) {
        int sum = 0 ;
        int left = 0 ;
        int minCount = Integer.MAX_VALUE;
        for (int i =0 ; i < nums.length ;i++){
            sum = sum + nums[i];
            while (sum >= s){
                minCount = Math.min(minCount,i+1-left);
                sum = sum -  nums[left];
                left++;
            }
        }
        return minCount != Integer.MAX_VALUE ? minCount : 0;
    }
```

### 189旋转数组
- 问题
给定一个数组，将数组中的元素向右移动 k 个位置，其中 k 是非负数。 

- 用例
```js
输入: [1,2,3,4,5,6,7] 和 k = 3
输出: [5,6,7,1,2,3,4]
解释:
向右旋转 1 步: [7,1,2,3,4,5,6]
向右旋转 2 步: [6,7,1,2,3,4,5]
向右旋转 3 步: [5,6,7,1,2,3,4]

输入: [-1,-100,3,99] 和 k = 2
输出: [3,99,-1,-100]
解释: 
向右旋转 1 步: [99,-1,-100,3]
向右旋转 2 步: [3,99,-1,-100]

```

尽可能想出更多的解决方案，至少有三种不同的方法可以解决这个问题。
要求使用空间复杂度为 O(1) 的 原地 算法。

- 思路
[leecode题解](https://leetcode-cn.com/problems/rotate-array/solution/xuan-zhuan-shu-zu-by-leetcode/)

####  暴力法
旋转k次，每次将数组旋转一个元素。

- 时间复杂度：O(n*k) 。每个元素都被移动 1 步（O(n) k次（O(k) 。
- 空间复杂度：O(1),没有使用额外空间

```java
 public void rotate(int[] nums, int k) {

        int temp, previous;
        for (int i = 0; i < k; i++) {
            previous = nums[nums.length - 1];
            for (int j = 0; j < nums.length; j++) {
                temp = nums[j];
                nums[j] = previous;
                previous = temp;
            }
        }
}
```

#### 使用额外数组
算出每一个元素的最终位置，使用新得数组，将元素放到对应位置。
最终位置 =  (i + k ) % 数组长度

- 时间复杂度： O(n) 。将数字放到新的数组中需要一遍遍历，另一边来把新数组的元素拷贝回原数组。
- 空间复杂度： O(n)。另一个数组需要原数组长度的空间。

```java
    public void rotate(int[] nums, int k) {
        int length = nums.length;
        int target = 0;
        int[] result = new int[length];
        for (int i = 0; i < length; i++) {
            target = (i + k) % length;
            result[target] = nums[i];
        }
        for (int i = 0; i < length; i++) {
            nums[i] = result[i];
        }

    }
 
```

#### 使用反转
旋转数组 k 次， k%n 个尾部元素会被移动到头部，剩下的元素会被向后移动。
首先将所有元素反转，然后旋转前k个元素，再反转后面 n - k个元素

```js
假设 n=7 且 k=3 。

原始数组                  : 1 2 3 4 5 6 7
反转所有数字后             : 7 6 5 4 3 2 1
反转前 k 个数字后          : 5 6 7 4 3 2 1
反转后 n-k 个数字后        : 5 6 7 1 2 3 4 --> 结果

```
- 时间复杂度：O(n) 。 n 个元素被反转了总共 3 次。
- 空间复杂度：O(1) 。 没有使用额外的空间。

#### 使用环状替换

- 时间复杂度：O(n) 。 只遍历每个元素一次。
- 空间复杂度：O(1) 。 没有使用额外的空间。
```java
 public void rotate(int[] nums, int k) {
        k = k % nums.length;
        int count = 0;
        for (int start = 0; count < nums.length; start++) {
            int current = start;
            int prev = nums[start];
            do {
                int next = (current + k) % nums.length;
                int temp = nums[next];
                nums[next] = prev;
                prev = temp;
                current = next;
                count++;
            } while (start != current);
        }
    }

```

### 119杨辉三角II
- 问题
给定一个非负索引 k，其中 k ≤ 33，返回杨辉三角的第 k 行。

- 用例
```js
输入: 3
输出: [1,3,3,1]
```

- 思路
第k行第i个元素计算公式(i >= 1),第一个元素pre= 1,需要记录前一个元素的值
```
j = pre * ( k - i + 1) /i
```

- 解法
```java
    public List<Integer> getRow(int rowIndex) {
        List<Integer> ans = new ArrayList<>();
        long pre = 1;
        ans.add(1);
        int end = rowIndex;
        for (int k = 1; k <= rowIndex; k++) {
            long cur = pre * (rowIndex - k + 1) / k;
            ans.add((int) cur);
            pre = cur;
        }
        return ans;
    }
```

