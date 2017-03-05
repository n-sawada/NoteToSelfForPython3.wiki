### ソート
#### クイックソート
<pre>
# coding: utf-8
# Here your code !
# 参考：https://www.codereading.com/algo_and_ds/algo/quick_sort.html
# O(n^(2)-nlogn)

def quicksort(seq):
    if len(seq) < 1:
        return seq
    
    pivot = seq[0]
    left = []
    right = []
    
    for i, item in enumerate(seq):
        if i == 0:
            continue
        
        if item < pivot:
            left.append(item)
        else:
            right.append(item)
    
    left = quicksort(left)
    right = quicksort(right)
    
    center = [pivot]
    
    return left + center + right

seq = [i for i in list(input())]  # e.g., 11281293218934
print(quicksort(seq))
</pre>
    
### スタック
#### かっこ対応チェックプログラム
<pre>
# coding: utf-8
# Here your code !

def not_open_parenthesis(subscript):
    print(str(subscript+1) +"文字目に対応する開きかっこがありません")

# s = "y=16/[{4*(5+3)}+(6-2)]" # OK
# s = "2=3-1" #かっこなし
# s = "y=16/[{{4*(5+3)}+(6-2)]" # 開きかっこ多い
# s = "(2=3)-1)"

s = str(input())
list = []
for i, v in enumerate(s):
    
    if v == "(" or v == "[" or v =="{":
        list.append(v)
    elif v == ")":
        if len(list) == 0:
            list.append(v)
            not_open_parenthesis(i)
            break
        if list[-1] == "(":
            list.pop()
        else:
            not_open_parenthesis(i)
            break
    elif v == "]":
        if len(list) == 0:
            list.append(v)
            not_open_parenthesis(i)
            break

        if list[-1] == "[":
            list.pop()
        else:
            not_open_parenthesis(i)
            break
    elif v == "}":

        if len(list) == 0:
            list.append(v)
            not_open_parenthesis(i)
            break

        if list[-1] == "{":
            list.pop()
        else:
            not_open_parenthesis(i)
            break
    else:
        pass

if i == len(s) - 1 and len(list) == 0:
    print("かっこの対応OK, もしくはかっこなし")
</pre>


### 重複組合せ
#### 開き直り数
<pre>
# coding: utf-8
# Here your code !

import itertools 

elements = [i**i for i in range(10)] #[1, 1, 4, 27, 256, 3125, 46656, 823543, 16777216, 387420489]
elements[0] = 0 # リスト０番目を修正

for i in range(1,11):
    combination = list(itertools.combinations_with_replacement(range(10),i))

    for j in combination:
        
        summary = sum([elements[x] for x in j])
        compare = tuple(map(int,sorted(list(str(summary)))))
        
        if compare == j:
        	print(summary)
</pre>

### りんご10個を３人で分けるパターン
<pre>
tatal = 0
pattern = 0;
for i in range(10):
    for j in range(10):
        for k in range(10):
            tatal = i + j + k
            if tatal == 10:
                pattern += 1
print(pattern)
</pre>

### りんごM個をN人に分けるパターン
##### for文の限界->深さ優先検索
<pre>
def dfs(M, N): # M:🍎の数、N:人数
    
    if N == 1:
        return 1
        
    pattern = 0
    for i in range(M+1):
        pattern += dfs(M-i, N-1)
    return pattern

print(dfs(10,3))
</pre>

### 手紙の出し方
##### 深さ優先検索
<pre>
# coding: utf-8
# Here your code !

#http://arc009.contest.atcoder.jp/tasks/arc009_3

def letter(pos, used, wrong_rest):
    
    N = 4
    # K = 1
    
    if pos == N:
        print("wrong_rest", wrong_rest)
        print("used", used)
        if wrong_rest == 0:
            return 1
        return 0

    pattern = 0
    
    for i in range(N):
        if used[i]:
            continue
        
        used[i] = True
        print(i, pos)
        next_wrong_rest = wrong_rest
        
        if i is not pos:
            next_wrong_rest -= 1
        
        pattern += letter(pos+1, used, next_wrong_rest)
        used[i] = False

    return pattern

N = 4
used = [False for i in range(N)]
print (letter(0,used,3))
</pre>

