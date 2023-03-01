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
     my_text = my_entry.get()
     print('The ticker is', my_text)
     my_win.destroy()
     return
# To add an exit button to call the above function for exiting
* tk.Button(my_win,text="Exit Now", command = my_exit).pack(side=tk.BOTTOM)
# This is the main function of the window
* my_win.mainloop()


# Ticker to plot
* import tkinter as tk
* import datetime as dt
* import matplotlib.figure as fig
* import matplotlib.backends.backend_tkagg as bac
* def PlotChart():
*     mydates = [2011,2012,2013,2014,2015,2016,2017,2018,2019,2020]
*     myprices = [1, 3, 2, 5, 4, 6, 9, 8, 7, 0]
                          
1.  create a figure that will contain our plot
    * myfig = fig.Figure(figsize=(5, 4))
2. add a subplot
    * myplot = myfig.add_subplot()
  
3. plot the graph
    * myplot.plot(mydates, myprices, color='red', marker='o', linestyle='dashed', linewidth=1, markersize=2, label='Stock')
    * myplot.legend(loc='upper left')
    * myplot.set_xlabel('Year')
    * myplot.set_ylabel('Price')
    * myplot.tick_params(axis='x', rotation=10)
    
4. create the Tkinter canvas containing the Matplotlib figure
    * mycanvas = bac.FigureCanvasTkAgg(myfig, master=mywin)  
    * mycanvas.draw()
  
5. place the canvas on the Tkinter window
    * mycanvas.get_tk_widget().place(x=0, y=20)

* def QuitNow():
    * mywin.destroy()

* mywin = tk.Tk()
* mywin.geometry('500x500')
* mywin.title('Plotting in Tkinter')
* tk.Button(master=mywin, text="Plot Chart", command = PlotChart).pack(side=tk.TOP)
* tk.Button(master=mywin, text="Quit Now", command= QuitNow).pack(side=tk.BOTTOM)
* mywin.mainloop()

# Use Pandas to read stock price data from a CSV file and plot on a window
* import tkinter as tk
* import pandas as pd
* import matplotlib.figure as fig
* import matplotlib.backends.backend_tkagg as bac
* def PlotChart():
*      my_ticker = my_ticker_entry.get()
*      filename = my_ticker + '.csv'
*      my_data = pd.read_csv(filename, header=0, index_col='Date', parse_dates=True)
*      #print(type(mydata))
*      adjclose = my_data['Adj Close']
*      #adjclose = adjclose.drop(pd.date_range('2016-01-01', '2020-12-31'), errors='ignore')
*      #create a figure that will contain our plot
*      myfig = fig.Figure(figsize = (5, 4))
  
*      #add a subplot
*      myplot = myfig.add_subplot()
  
*      #plot the graph
*      myplot.plot(adjclose, color='red', marker='o', linestyle='solid', linewidth=1, markersize=2, label=my_ticker)
*      myplot.legend(loc='upper left')
*      myplot.set_xlabel('Year')
*      myplot.set_ylabel('Adj Close Price')
*      myplot.tick_params(axis='x', rotation=10)
*     
*      #create the Tkinter canvas containing the Matplotlib figure
*      mycanvas = bac.FigureCanvasTkAgg(myfig, master = mywin)
*      mycanvas.draw()
*   
*      #place the canvas on the Tkinter window
*      mycanvas.get_tk_widget().place(x=0, y=70)
  
*def QuitNow():
    mywin.quit()
    mywin.destroy()

* mywin = tk.Tk()
* mywin.geometry('500x500')
* mywin.title('Plotting in Tkinter')
* tk.Label(mywin, text = 'Ticker').pack(side=tk.TOP)
* my_ticker_entry = tk.StringVar(mywin)
* tk.Entry(mywin, textvariable = my_ticker_entry).pack(side=tk.TOP)
* tk.Button(master=mywin, text="Plot My Chart", command = 
* PlotChart).pack(side=tk.TOP)
* tk.Button(master=mywin, text="Quit Now", command= QuitNow).pack(side=tk.BOTTOM)
* mywin.mainloop()

