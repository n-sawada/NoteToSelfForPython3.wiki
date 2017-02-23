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
