> Market sentiment refers to the overall attitude of investors toward a particular security or financial market: optimistic or pessimistic. We can analyze the sentiment of Tesla's earnings calls. Publicly-traded companies such as TSLA hold a conference call where they discuss their quarterly financial performance and future outlook. To investors and analysts, these calls provide valuable insight into the state of a company, which can inform their fundamental analyses and trading decisions. The overall sentiment of an earnings call could be quickly determined in order to provide a rough idea of the company’s future outlook.

* def analyze_words(sentence, year):
*     positive_words = ['achieve', 'best', 'exceed', 'surpass', 'great']     #In class: 'achieved', 'best', 'exceeded', and 'surpassed'
*     negative_words = ['decrease', 'hell', 'lost', 'reduction']             #In class: 'decreased', 'hell', 'lost', and 'reduction'
*     positive_count = 0
*     negative_count = 0
*     
*     # +++ Your Code Below +++
*     word_list = sentence.split(' ')    #通过‘ ’ 空格分割7

*     for x in word_list:
*         for each_positive_word in positive_words:
*             if x == each_positive_word:          #x.upper() = each_positive_word.upper()
*                 positive_count = positive_count + 1
*         for each_negative_word in negative_words:
*             if x == each_negative_word:
*                 negative_count = negative_count + 1
*  
*     # +++ Your Code Above +++
*             
*     print("In year", year, "Elon Musk said:", sentence)
*     print("Num of positive words =", positive_count)
*     print("Num of negative words =", negative_count)
*     
*    
*     
* news1 = "We were in production for the first six months of this year — man, it was hell and then we just managed to sort of climb out of hell basically part way through June. And now our production line is humming."
* news2 = "Great. Thank you. So Q1 2021 was a record quarter on many levels. Tesla achieved record production, deliveries and surpassed  billion in non-GAAP net income for the first time. We have seen a real shift in customer perception of electric vehicles and our demand is the best we have ever seen. So this is – if you talk about, we are used to seeing a reduction in demand in the first quarter and we saw an increase in demand that exceeded the normal seasonal reduction in demand in Q1."
* analyze_words(news1, 2016)
* analyze_words(news2, 2021)