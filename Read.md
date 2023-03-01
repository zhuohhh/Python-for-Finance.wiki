* import difflib as dl
* import FinNews as fn
* newsfeed = fn.CNBC(topics=['finance', 'earnings'])
* newslist = newsfeed.get_news()
* first_news = newslist[0]
* first_news_detail = first_news['summary_detail']
* first_news_detail_value = first_news_detail['value']
* first_news_detail_value = newslist[0]['summary_detail']['value']
* for eachnews in newslist:
*     print(eachnews['summary_detail']['value'],'\n')

* mynewslist = []
* for eachnews in newslist:
*     mynewslist.append(eachnews['summary_detail']['value'])
* mynewsline = " ".join(mynewslist)  