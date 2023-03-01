# Change current working directory
* import os
* os.getcwd()
* os.chdir('c:/temp')
* os.listdir()#显示文件夹中所有文件
* for filename in os.listdir(): print(filename)

# Save text to a file
* mytext = "Hello World"
* myfile = open('c:/temp/mytextfile.txt', 'w') #在文件中输入新内容，将覆盖原有内容
* myfile.write(mytext)
* myfile.close()

# Append to a file
* myfile = open('mytextfile.txt', 'a')  #在打开的文件后面继续添加
* mytext = 'I like Python!\n'
* myfile.write(mytext)
* myfile.close()

# Read text (line-by-line) from a file 
* myfile = open('c:/temp/mytextfile.txt', 'r') #只读，不可添加
* for eachline in myfile: print(eachline)
* for eachline in myfile: print(eachline.rstrip())
* myfile.close()
