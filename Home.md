##文字列

###特殊文字考慮
<pre>
print('C:\some\name') # \nで改行される
print(r'C:\some\name') #C:\some\name
</pre>

###複数行
<pre>
print("""\
	Usage: thingy [OPTIONS]
	-h              Display ...
	-H hostname     Hostname to ...
""")
# Usage: thingy [OPTIONS]
# 	-h              Display ...
# 	-H hostname     Hostname to ...
</pre>

###長い文字列の連結
<pre>
text = ('Put several '
	'to have them')
print(text)
# Put several to have them
</pre>

###index, slicing
<pre>
word = "Python"
print(word[0])   # P
print(word[-2])  # o
pirnt(word[0:2]) # Py
print(word[:2])  # Py
print(word[2:])  # thon

#+---+---+---+---+---+---+
# | P | y | t | h | o | n |
# +---+---+---+---+---+---+
# 0   1   2   3   4   5   6
#-6  -5  -4  -3  -2  -1
</pre>


##配列（リスト）

<pre>
squares = [1, 4, 9, 16, 25]
print(squares[0]) #1
</pre>

###要素取得
<pre>
print(squares[1]) #4
print(squares[-1]) #25
print(squares[-3]) #9
</pre>

###スライス表記
<pre>

print(squares[0:2]) # [1, 4] ※[i:j] i番目の要素を含めてj個連続した要素を取得する
</pre>

###新しいリスト返す
<pre>
print(squares[:]) #[1, 4, 9, 16, 25]
</pre>

###連結
<pre>
print(squares + [36, 49, 64, 81, 100]) #[1, 4, 9, 16, 25, 36, 49, 64, 81, 100]
print(squares) #[1, 4, 9, 16, 25]
</pre>

###入れ子
<pre>
a = ['a', 'b', 'c']
n = [1, 2, 3]
x = [a, n]
print(x) # [['a', 'b', 'c'], [1, 2, 3]]
print(x[0]) # ['a', 'b', 'c']
print(x[0][1]) #'b'
</pre>

### リスト内包表記

####要素をリストに追加
#####better
<pre>
squares = [i**2 for i in range(10)]
print(squares) #[0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
</pre>

#####not good
<pre>
squares = []
for i in range(10):
	squares.append(i**2)
print(squares)
</pre>

#### 条件に合った要素だけをリストに追加
#####better
<pre>
li = [i for i in range(10) if not i % 2 == 0]
print(li) #[1, 3, 5, 7, 9]
</pre>

#####not good
<pre>
li = []
for i in range(10):
	if i % 2 == 0:
		continue
	li.append(i)
print(li)
</pre>

###index検索
<pre>
x = [3,8,4,0,2,1]
if 4 in x: #そもそも値が存在しないとx.index（）でエラーとなるため存在チェックしている
    print(x.index(4)) # 2
</pre>

###浅いコピーと深いコピー
####浅いコピーではmutableなコピー先自体が変化すると参照切れる。また、コピー先のリスト要素を変更するとコピー元も影響を受ける。一方、深いコピーは厳密に要素までコピーするためコピー元に影響しない。
<pre>
original_shallow = [[0], 1]
shallow = original_shallow[:]

print(shallow) #[[0], 1]
print(original_shallow) #[[0], 1]

shallow[1] = 2
print(shallow) #[[0], 2]
print(original_shallow) #[[0], 1]

shallow[0][0] = 'shallow'
print(shallow) #[['shallow'], 2]
print(original_shallow) #[['shallow'], 1]

import copy
original_deep = [[0], 1]
deep = copy.deepcopy(original_deep)

print(deep) #[[0], 1]
print(original_deep) #[[0], 1]
deep[0][0] = 'deep'
print(deep) #[['deep'], 1]
print(original_deep) #[[0], 1]
</pre>


##ディクショナリ mutable

###追加
<pre>
tel = {'jack': 4098, 'sape': 4139}
tel['davis'] = 4127
print(tel) # {'jack': 4098, 'sape': 4139, 'davis': 4127}
</pre>

###削除
<pre>
del tel['sape']
print(tel) # {'jack': 4098, 'davis': 4127}
</pre>

###キーだけ取得
<pre>
keys = list(tel.keys())
print(keys) # ['jack', 'davis']
</pre>

###ソートしたキー取得
<pre>
sorts = sorted(tel.keys())
print(sorts) # ['davis', 'jack']
</pre>

###キーが存在するか
<pre>
is_contained = 'davis' in tel
print(is_Contained) # True
</pre>

###キーが存在しないか
<pre>
is_not_contained = 'Marry' not in tel
print(is_not_contained) #True
</pre>

###色々な辞書の作り方

####dict() タプル
<pre>
dic = dict([('dog', 1234), ('cat', 2345), ('mouse', 3456)])
print(dic) # {'mouse': 3456, 'dog': 1234, 'cat': 2345}
</pre>

####dict() simple
<pre>
simple_dic = dict(dog=1234, cat=2345, mouse=3456)
print(simple_dic) # {'mouse': 3456, 'dog': 1234, 'cat': 2345}
</pre>

###辞書内包表現
<pre>
inner_dic = {x: x**2 for x in (2, 4, 6)}
print(inner_dic) # {2: 4, 4: 16, 6: 36}
</pre>

##ループテクニック

###辞書：キー、バリューを取得する
<pre>
knights = {'gallahad': 'the pure', 'robin': 'the brave'}
for key, value in knights.items():
	print(key + ":" + value)
# gallahad:the pure
# robin:the brave
</pre>


###リスト：インデックスも取得する
<pre>
for i, v in enumerate(['tic', 'tac', 'toe']):
	print(i, v)
# 0 tic
# 1 tac
# 2 toe
</pre>

###リスト：値のみ取得する
<pre>
for i, v in enumerate(['tic', 'tac', 'toe']):
    print(v)
# tic
# tac
# toe
</pre>

###２つのリストの要素を組み合わせる
<pre>
questions = ['name', 'quest', 'favorit color']
answers = ['Miki', 'the holy grail', 'blue']

for q, a in zip(questions, answers):
	print('What is your {0}? It is {1}'.format(q, a))

# What is your name? It is Miki
# What is your quest? It is the holy grail
# What is your favorit color? It is blue
</pre>


###逆順にループ
<pre>
for i in reversed(range(1, 10, 2)):
	print(i)
# 9
# 7
# 5
# 3
# 1
</pre>


### 線形検索
<pre>
# input: 2
# list: [9, 6, 7, 8, 2, 4, 3, 0, 1, 5]
# output: 4
import random

items = [i for i in range(10)]
random.shuffle(items)
print(items)

s = int(input())

for i, v in enumerate(items):
    if s == v:
        print(i)
        break
</pre>

### バイナリサーチ
#### オーダー(log(n))
<pre>
# base on paiza.io (https://paiza.io/projects/new)
# input: 100, search: 8, test result: 0.03 sec.
# input: 10,000, search: 400, test result: 0.04 sec.
# input: 1,000,000, search: 1000, test result: 0.1 sec.

import random, math

items = [i for i in range(1000000)]
s = int(input())

low = 0
high = len(items)

if s < items[low] or items[high - 1] < s:
    print("検索範囲外です")
else:
    while low != high:
        center = math.floor((low + high) / 2)
        if s < items[center]:
            high = center - 1
        elif items[center] < s:
            low = center + 1
        else:
            break
    print("見つけた! " + str(s))
</pre>


### バイナリサーチ（配列に同じ数が含まれている場合先頭の数の要素を返す）
#### オーダー(log(n))
<pre>
import random, math

items = [1,1,2,2,3,3,3,3,7]

s = int(input())

low = 0
high = len(items)

if s < items[low] or items[high - 1] < s:
    print("検索範囲外です")
else:
    while low < high:
        center = math.floor((low + high) / 2)
        if items[center] < s:
            low = center + 1
        else:
            high = center
    print("見つけた! " + str(low))
</pre>

### 関数定義
####デフォルト値、キーワード渡しで可変個の引数、チェーンメソッドの簡略表現できる
<pre>
def test_method(a=True, b=False, c=True):
    if a:
        print("a")
    else:
        print("not a")
        
    if b:
        print("b")
    else:
        print("not b")
    if c:
        print("c")
    else:
        print("not c")

print(test_method()) # a, not b, c
print("----")
print(test_method(a=False)) # not a, not b, c
print("----")
print(test_method(b=True)) # a, b, c
</pre>

####ミュータブルなオブジェクトを引数にした場合に気をつけること

<pre>
def function(n, list1, list2):
    n = n + 1
    list1.append(3)
    list2 = [4, 5, 6]

x = 5
y = [1, 2]
z = [4, 5]
function(x, y, z)

print(x, y, z) # 5, [1, 2, 3], [4, 5]
</pre>

function(x, y, z)開始時  
x -> 5 <- n  
y -> [1, 2] <- list1  
z -> [4, 5] <- list2  

function(x, y, z)終了時  
x -> 5 n -> 6  
y -> [1, 2, 3] <- list1  
z -> [4, 5] list2 -> [4, 5, 6]  

* xはイミュータブルだから変化なし
* yはyが参照している実際のリストが変更されたため変化している
* zは, function関数内でlist2が[4, 5, 6]を新しい参照先に設定されたたため、変化なし
