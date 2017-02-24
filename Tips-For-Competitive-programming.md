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
