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

###スライス表記
<pre>
print(squares[-1]) #25
print(squares[-3]) #9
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














