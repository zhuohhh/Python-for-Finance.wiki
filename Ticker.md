# Graphic user interface
* import tkinter as tk
# To open a new window
* my_win = tk.Tk() #create a window
* my_win.mainloop() #window exists
* my_win.geometry('300x200')
* my_win.title('My Window')
# To add a text label on the window
* tk.Label(my_win, text = 'I am interested in a stock ticker:').pack(side=tk.TOP)
# To add a text entry box
* my_entry = tk.StringVar(my_win)
* tk.Entry(my_win, textvariable = my_entry).place(x=100, y=50)
# To create a function for destroy everything including the window itself
* def my_exit():
*     my_text = my_entry.get()
*     print('The ticker is', my_text)
*     my_win.destroy()
*     return
# To add an exit button to call the above function for exiting
* tk.Button(my_win,text="Exit Now", command = my_exit).pack(side=tk.BOTTOM)
# This is the main function of the window
* my_win.mainloop()