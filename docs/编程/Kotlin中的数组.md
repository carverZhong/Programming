## Kotlin中的数组
本文总结下Kotlin中数组的用法。

### 1.创建数组
创建数组有两种方式：
- 通过封装的静态工具方法创建，比如``arrayOf()``， ``arrayOfNulls()`` 或者 ``emptyArray()``。
- 通过``Array``的构造函数。

以下是通过静态工具方法创建的示例：
```kotlin
// 需要声明类型
val a1 = emptyArray<String>()
println(a1.joinToString()) // 无数据
// 需要声明类型和数组大小
val a2 = arrayOfNulls<String?>(6)
println(a2.joinToString()) // null, null, null, null, null, null
// 需要填写所有的内容
val a3 = arrayOf("a", "b", 2)
println(a3.joinToString()) // a, b, c
```
以下是通过构造函数创建的示例：
```kotlin
val a1 = Array<String>(3) { "a" }
println(a1.joinToString()) // a, a, a
val a2 = IntArray(3) { it * it }
println(a2.joinToString()) // 0, 1, 4
```

### 2.原生类型的数组
为了避免封箱拆箱，Kotlin中还有原生类型的数组，分别如下：
- BooleanArray 对应Java boolean[]
- ByteArray	对应Java byte[]
- CharArray	对应Java char[]
- DoubleArray 对应Java double[]
- FloatArray 对应Java float[]
- IntArray 对应Java int[]
- LongArray 对应Java long[]
- ShortArray 对应Java short[]

### 3.常用方法
#### 3.1 拷贝
以下是实现浅拷贝的几种方式：
```kotlin
// 1. 使用 copyOf
val originalArray = arrayOf(1, 2, 3, 4, 5)
val cp1 = originalArray.copyOf()
println(cp1.joinToString()) // 1, 2, 3, 4, 5
val cp2 = originalArray.copyOf(3)
println(cp2.joinToString()) // 1, 2, 3

// 2. 使用 clone
val cp3 = originalArray.clone()
println(cp3.joinToString()) // 1, 2, 3, 4, 5

// 3. 使用System.arraycopy()
val cp4 = arrayOfNulls<Int>(originalArray.size)
System.arraycopy(originalArray, 0, cp4, 0, cp4.size)
println(cp4.joinToString()) // 1, 2, 3, 4, 5
```

#### 3.2 排序
数组直接有排序的方法可以用，下面是基于原数组排序的方法：
```kotlin
val numbers = arrayOf(3, 1, 4, 1, 5, 9)
numbers.sort() // 升序排序：[1, 1, 3, 4, 5, 9]
numbers.sortDescending() // 降序排序：[9, 5, 4, 3, 1, 1]

val words = arrayOf("apple", "banana", "cherry")
words.sortBy { it.length } // 按长度升序排序：["apple", "cherry", "banana"]
words.sortByDescending { it.length } // 按长度降序排序：["banana", "cherry", "apple"]

val numbers2 = arrayOf(3, 1, 4, 1, 5, 9)
numbers2.sortWith(compareBy { it }) // 升序排序：[1, 1, 3, 4, 5, 9]
numbers2.sortWith(compareByDescending { it }) // 降序排序：[9, 5, 4, 3, 1, 1]
```
- sort()：对数组进行升序排序。
- sortDescending()：对数组进行降序排序。
- sortBy()：根据指定的条件对数组进行升序排序。
- sortByDescending()：根据指定的条件对数组进行降序排序。
- sortWith(): 使用自定义的 Comparator 对数组进行排序。

下面的方法排序后会返回一个新数组，原数组不变：
```kotlin
val numbers = arrayOf(3, 1, 4, 1, 5, 9)
val sortedNumbers = numbers.sorted() // 升序排序：[1, 1, 3, 4, 5, 9]
val sortedDescNumbers = numbers.sortedDescending() // 降序排序：[9, 5, 4, 3, 1, 1]

val words = arrayOf("apple", "banana", "cherry")
val sortedByLength = words.sortedBy { it.length } // 按长度升序排序：["apple", "cherry", "banana"]
val sortedByDescLength = words.sortedByDescending { it.length } // 按长度降序排序：["banana", "cherry", "apple"]

val numbers2 = arrayOf(3, 1, 4, 1, 5, 9)
val sortedWithNumbers = numbers2.sortedWith(compareBy { it }) // 升序排序：[1, 1, 3, 4, 5, 9]
```
- sorted()：返回一个新数组，对新数组进行升序排序。
- sortedDescending()：返回一个新数组，对新数组进行降序排序。
- sortedBy()：返回一个新数组，根据指定的条件对新数组进行升序排序。
- sortedByDescending()：返回一个新数组，根据指定的条件对新数组进行降序排序。
- sortedWith(): 返回一个新数组，使用自定义的 Comparator 对新数组进行排序。
