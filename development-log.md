### October 27, 2018
Exploratory data analysis for market and news data ([see this notebook](https://github.com/gzhami/two_sigma_news_sentiments/blob/master/Two%20Sigma%20EDA%20by%20George.ipynb)), below are the key findings/points to discuss.

I. Market Data Analysis:
* One assetName can correspond to several assetCode's, e.g. Wendys Co: ['TRYb.N', 'WEN.N', 'WEN.O']
* There are 110 out of 3780 assetCode's without known assetName's (assetName set to be Unknown).
* All the timestamps are of the same time at 22:00:00, meaning they are End-of-Day data. Thus when processing each entry, we can take all news at this date to be known.
* The raw open/close prices are not adjusted with stock splits/dividends (e.g. Apple stock split). If we are using raw price data, take care. 
* Summary statistics of market price data are calculated. There is also summary across all the names.

II. News Data Analysis:
* Each items in the dataframe **DOES NOT** correspond to a news feed, but to a (news,asset) combination. This means that if a piece of news mentioned 10 companies, it will appear 10 times instead of once. It is because each asset has different relevance value in the same news.
* There are 6340206 sourceId's. However, this information is hard to interpret. 
* For urgency, 1 mean alert, 3 means article, what does 2 mean?
* The "takeSequence" variable is also suspicious. If we interpret it as number of times the same news appears, it makes little sense that some news appears 97 times (the maximum number of "takeSequence" in the data, whose headline is 'BSE Block Deal ICICI Bank 200000 shares at 1098.80 INR  <ICBK.BO>').
* [headlineTag](https://customers.reuters.com/community/fixedincome/hints/headline.aspx) would be useful for weighting different news.
* alerts only have headline, so the "bodySize" of alerts are zero.
* Some news feed mentions many companies (up to 43). For example, [U.S. research roundup](https://www.reuters.com/article/research-us-idUSL3N12U3BS20151030), where analyst recommendations are summarized in one article. In this case, however, it is not possible to include all the company names in the headline.
* The majority (94.5%) of news are about specific companies rather general economy situation.
* Topic codes are useful for **classifying news feeds**. For detailed information, see [Reuter Codes](https://customers.reuters.com/training/trainingCRMdata/promo_content/ReutersCodes.pdf) and [Topic Codes](https://liaison.reuters.com/tools/topic-codes)



### October 26, 2018
* Literature review: [JPMorgan Big Data and AI Strategies](http://valuesimplex.com/articles/JPM.pdf)
* Case 1 (pp. 32): Using Twitter Sentiment to trade S&P 500 ([iSentiment](http://isentium.com/))
* Case 2 (pp. 34): Using News Sentiment to trade Bonds, Currencies and Commodities ([RavenPack](https://www.ravenpack.com/))
 
### October 25, 2018
* uploaded data to cloud
* data curation and basic examination of data
* For the weekends, I will be in California. However, during weekends, I will work on data exploratory analysis then draft several potential strategies we can use. (I researched about sign of strength and sign of weakness strategies confluence with news sentiment). 
* For George, please also spend some time researching about potential strategies we can use. Maybe dig into JPMorgan's strategy base and come up with some suggestions by Monday. 
* Get familiar with basic usage of git (George)

### October 24, 2018

* timeline
* kernel set-up
* understand workflow

--Zihan