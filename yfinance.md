* import yfinance as yf
* import tkinter as tk
* import matplotlib.figure as fig
* import matplotlib.backends.backend_tkagg as bac
* def PlotChart():
*     my_ticker = my_ticker_entry.get()
*     my_data = yf.download(my_ticker, '2016-06-01', '2021-06-01')
*     adjclose = my_data['Adj Close']
*     
*     my_ticker2 = my_ticker_entry2.get()
*     my_data2 = yf.download(my_ticker2, '2016-06-01', '2021-06-01')
*     adjclose2 = my_data2['Adj Close']
*     
*     # create a figure that will contain our plot
*     myfig = fig.Figure(figsize = (4, 3))
*   
*     # add a subplot
*     myplot = myfig.add_subplot()
*   
*     # plot the graph
*     myplot.plot(adjclose, color='red', label=my_ticker)
*     myplot.plot(adjclose2, color='blue', label=my_ticker2)
*     
*     myplot.legend(loc='upper left')
*     
*     # create the Tkinter canvas containing the Matplotlib figure
*     mycanvas = bac.FigureCanvasTkAgg(myfig, master = mywindow)  
*     mycanvas.draw()
*   
*     # place the canvas on the Tkinter window
*     mycanvas.get_tk_widget().place(x=1, y=110)
*   
* def QuitNow():
*     mywindow.quit()
*     mywindow.destroy()
* mywindow = tk.Tk()
* mywindow.geometry('400x450')
* mywindow.title('Plotting in Tkinter')
* tk.Label(mywindow, text = 'Ticker').pack(side=tk.TOP)
* my_ticker_entry = tk.StringVar(mywindow)
* tk.Entry(mywindow, textvariable = my_ticker_entry).pack(side=tk.TOP)
* tk.Label(mywindow, text = 'Ticker 2').pack(side=tk.TOP)
* my_ticker_entry2 = tk.StringVar(mywindow)
* tk.Entry(mywindow, textvariable = my_ticker_entry2).pack(side=tk.TOP)
* tk.Button(master=mywindow, text="Plot My Chart", command = PlotChart).pack(side=tk.TOP)
* tk.Button(master=mywindow, text="Quit Now", command= QuitNow).pack(side=tk.BOTTOM)
* mywindow.mainloop()