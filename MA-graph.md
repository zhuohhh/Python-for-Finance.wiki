* import yfinance as yf
* import pandas as pd

* data = yf.download('BILI','2023-01-01','2023-02-01') #panel,不会产生最后一天02-01

* adj_close = data['Adj Close'] #series

* #adj_close[1] 28.32

* #adj_close['2023-01-03']  当天值27.0


* pd.set_option('display.max_columns',None)


* #Ways of location

* #data['Adj Close']['2023-01-03'] 27.0
* #data.loc['2023-01-03','Adj Close']  同上
* #data.iloc[0][4]

* #data['Adj Close']['2023-01-03'] = 88
* #data.loc['2023-01-03','Adj Close'] = 99
* #data.iloc[0][4] = 77  可以赋值

* #data.loc['2023-01-03':'2023-01-06','Adj Close':'Volume']
* #data.iloc[0:4,4:6] two are the same

* pd.reset_option('min_columns')

* dates = data.index #DatetimeIndex(['2023-01-03', '2023-01-04', '2023-01-05', '2023-01-06',
*                #'2023-01-09', '2023-01-10', '2023-01-11', '2023-01-12',
*                #'2023-01-13', '2023-01-17', '2023-01-18', '2023-01-19',
*                #'2023-01-20', '2023-01-23', '2023-01-24', '2023-01-25',
*                #'2023-01-26', '2023-01-27', '2023-01-30', '2023-01-31'],
*                #dtype='datetime64[ns]', name='Date', freq=None)
* firstday = dates[0]
* data.loc[firstday,'Adj Close']

* #    Date     Open  High    Low      Close  Adj Close    Volume
* #   Index     0       1      2...

* p_series = data['Adj Close']
* v_series = data['Volume']

* p_dict = p_series.to_dict()
* v_dict = v_series.to_dict()

* newp_series = pd.Series(p_dict) #失去标题
* newp_series.index.name = 'Trading day'
* newp_series.name = 'Daily Price'

* newdf = pd.concat([newp_series, v_series],axis=1) #没有axis=1，加在一列

* volume = data1['Volume']
* adjclose = data1['Adj Close']
* data2 = pd.concat([adjclose,volume],axis=1)


# 5-Day Simple Moving Average (SMA)
import datetime as dt
import tkinter as tk
import pandas as pd
import numpy as np
import yfinance as yf
import matplotlib.figure as fig
import matplotlib.backends.backend_tkagg as bac

def PlotChart():
    my_ticker = ticker_entry.get()
    begin_day = begin_date_entry.get()
    end_day = end_date_entry.get()
    mydata = yf.download(my_ticker, begin_day, end_day)
    adjclose = mydata['Adj Close']
    # print(type(mydata),'\n',mydata,'\n',type(adjclose),'\n',adjclose)
    p1 = adjclose.shift(1)
    p2 = adjclose.shift(2)
    p3 = adjclose.shift(3)
    p4 = adjclose.shift(4)
    # calculate Simple Moving Average (SMA)
    #sma_5day = (adjclose + p1 + p2 + p3 + p4)/5
    #print(sma_5day)
    
    # create a figure that will contain our plot
    myfig = fig.Figure(figsize = (9, 6))
  
    # add a subplot
    myplot = myfig.add_subplot(1, 1, 1)

    # plot the graph
    myplot.plot(adjclose, color='red', linestyle='solid', label=my_ticker)
    myplot.plot(sma_5day,color='blue', linestyle='solid')
    # ??? ???
    # ??? ???
    myplot.tick_params(axis='x', rotation=30)
    myplot.legend(loc='upper left')
    
    # create the Tkinter canvas containing the Matplotlib figure
    mycanvas = bac.FigureCanvasTkAgg(myfig, master = mywindow)  
    mycanvas.draw()
  
    # place the canvas on the Tkinter window
    mycanvas.get_tk_widget().place(x=1, y=45)
  
def QuitNow():
    mywindow.quit()
    mywindow.destroy()

mywindow = tk.Tk()
mywindow.geometry('900x700')
mywindow.title('Plotting Simple Moving Average (SMA)')

tk.Label(mywindow, text = 'Ticker').place(x=10, y=10)
ticker_entry = tk.StringVar()
tk.Entry(mywindow, textvariable = ticker_entry).place(x=60, y=12)

tk.Label(mywindow, text = 'Begin-date').place(x=240, y=10)
begin_date_entry = tk.StringVar()
tk.Entry(mywindow, textvariable = begin_date_entry).place(x=320, y=12)

tk.Label(mywindow, text = 'End-date').place(x=510, y=10)
end_date_entry = tk.StringVar()
tk.Entry(mywindow, textvariable = end_date_entry).place(x=580, y=12)

tk.Button(master=mywindow, text="Plot My Chart", command = PlotChart).place(x=770, y=6)
tk.Button(master=mywindow, text="Quit Now", command= QuitNow).pack(side=tk.BOTTOM)

mywindow.mainloop()

