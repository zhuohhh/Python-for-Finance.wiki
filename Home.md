Welcome to the Python-for-Finance wiki!

# Quote Signs in Quote Signs
* print("Hello World!")
* print("Hello "my" World!")
* print("Hello 'my' World!")
* print("Hello \"my\" World!")

# String Slice
* a = 'Tesla'
* print('a =', a)
* a[0]		->	 Tesla
* a[4]		->	 01234
* a[1:3]
* a[1:]
* a[:3]
* a[:]
* a[-1]
* a[-4:-2]	->	 Tesla
* a[-4:]		->	-54321
* a[:-2]

# Build-in functions for string
* b = a.lower() 
* a.upper()
* b = a.find("s")
* a.find("T")
* a.find("t")
* b = len(a)
* print('len(a) =', b)
* a.replace('e','E')
* b = a.replace('Te','Ford')

# Find details about a function
* help(len)

# String concatenation
* b = "Motors"
* print('b =',b)
* c = a + b
* print('c = a + b =', c)
* c = a + " " + b
* print ('c = a + " " + b =', c)
* b = 123
* print('b =',b)
* c = a + b
* c = a + str(b)   #转换为字符串
* print ('c = a + str(b) =', c)

# Function
* def concat(string1, string2):
*     newstring = string1 + string2
*     print("a + b =", newstring)

* def concat_space(string1, string2):
*     newstring = string1 + " " + string2
*     print("a + space + b =", newstring)

* def concat_num(string1, number2):
*     newstring = string1 + str(number2)
*     print("a + c =", newstring)
#使用上定义函数
* a = "Ford"
* b = 'Motors'
* concat(a,b)
* concat_space(a,b)
* c = 123
* d = "123"
* concat_num(a,c)
* concat_num(a,d)


# If-Then-Else
* def loveit(brand, stuff):
*     if brand == 'Tesla':
*         c = brand + " is my favorate " + stuff
*     else:
*         c = "I dislike " + brand + " " + stuff
*     print (c)
*     
* a = "Ford"
* b = "Motors"
* loveit(a, b)

* a = 'Tesla'
* b = 'Car'
* loveit(a, b)


# String substituion
*  a = 'Tesla'
*  b = 'Car'
*  c = "%s is my favorate %s" %(a, b)
*  c = "I hate %s %s" %(a, b)
# List
> LIST stores a list of elements. Each element in a list can be changed or deleted and a new element can be added to the list. It can be an empty list: a = [], a list of numbers: a = [1,2,3] or a list of strings: 

* fruits = ['apple', 'banana', 'cherry']
* print(fruits[0])
* print(fruits[1])
* print(fruits[2])

* a = [1 ,2, 3]
* len(a)
* a = [1, 2, 'abcd']
* len(a[1])
* len(a[2])
* a[2] = 3	

* b = ["JNJ"]
* c = a + b
* print("c = a + b = ", c)
* b = "JNJ"
* c = a + b #cannot work

* a.append("JNJ")
* a.append(123)
* print("a=", a)
* a.remove('JNJ')
* del(a[0])


> FOR loop is used when you have a block of code (such as print) which you want to repeat a fixed number of times. With the for loop we can execute a set of statements, once for each item in a list:

* for x in fruits:
     print(x)

* #Lists in a list
* a = ['GS', 100]
* b = ['TSLA', 200]
* c = [a, b]
* del(c)
* c = [['GS', 100], ['TSLA', 200]]
* c[0]
* c[0][1]
# Sort the elements in a list 
* a = ['GS', 'JNJ', 'V', 'TSLA']
* b = sorted(a)
* b = sorted(a, reverse=True)
* b = sorted(a, key=len)
* def Lastletter(s): return s[-1]
* b = sorted(a, key=Lastletter)

# How to split a sentence into word elements in a list:
* c = 'Python is very easy to learn'
* d = c.split(' ')

# How to combine the word elements in a list to construct a sentence:
* a = ['Python', 'is', 'very', 'easy', 'to', 'learn']
* b = ','.join(a)
* c = " ".join(a)

# Random number generator
import random as rd
* rd.randint(0, 10)
* words_list = ['Python', 'is', 'very', 'easy', 'to', 'learn']
* list_count = len(words_list)
* rand_id = rd.randint(0, list_count - 1)
* rand_word = words_list[rand_id]
* for i in range(10): print(words_list[rd.randint(0, list_count - 1)])

# Tuple 
> is a fixed list (can not be modifed after creation)
* a = ('GS', 'JNJ', 'V', 'TSLA')
* print(a[3])
* a.append('PFE')
* del(a[3])
* new_tuples = sorted(tuples, key=last_elem) #tuple排序

# Dictionary
* a = {'GS':10, 'JNJ':50, 'V':100, 'TSLA':200}
* print("Price of TSLA =", a['TSLA'])
* a['TSLA'] = 500
* print("Price of TSLA =", a['TSLA'])
* del(a['TSLA'])
* print("Price of TSLA =", a['TSLA'])
* a['PFE'] = 30
* print(a)

* 'TSLA' in a #True
* 'PFE' in a #False
* a.keys()
* a.values()

* def smtm(p):
    for stock in p:
        print(stock, p[stock][0], "shares: price =", p[stock][1])
    return
* p = {'APPL': [100, 11], 'GS': [200, 12], 'JNJ': [300, 13], 'TSLA': [400, 14]}
* smtm(p)
#多个key
* mydict = {'APPL': [100, 11], 'GS': [200, 22], 'JNJ': [300, 33], 'TSLA': [400, 44]}

* APPL	100	11
* GS	200	22
* JNJ	300	33
* TSLA	400	44

* You can get the list of keys or values of the dictionary:
* mydictkeylist = list(mydict.keys())
* mydictvaluelist = list(mydict.values())

* To iterate over a list:
* for i in mylist:
*     print(i)

* To iterate over a dict:
* for i in mydict:
*     print(mydict)

* for i in mydict:
*     print(mydict[i])

* for i in mydict:
*     print(mydict[i][0])

* for i in mydict:
*     print(mydict[i][1])


