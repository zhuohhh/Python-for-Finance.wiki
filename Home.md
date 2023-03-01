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
