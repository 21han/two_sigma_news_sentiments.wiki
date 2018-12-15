### December 10, 2018
#### Covariance Matrix Forecasting Model (continued from December 7)
* The model applies EWMA to produce forecasts of volatility and correlations   
* Use an exponential decay factor of 0.99 to target an investment horizon of 3-6 months   
* For detailed methodology see [RiskMetrics Technical Document ](http://eprints.ma.man.ac.uk/232/1/c..._ep2006_70.pdf)
* Theoretical justification of EWMA: [see here](https://stats.stackexchange.com/questions/126116/is-a-weighted-average-of-two-correlation-matrices-again-a-correlation-matrix)  

#### Portfolio Optimization Model (continued from December 7)
##### Model 1:
* The optimizer is robust in the sense that it introduces penalty to penalize concentrated portfolios. More specifically, by setting lower bounds and upper bounds on the proportion of asset classes (or sectors)   
* The optimizer is run on the pairwise weights, rather than directly on the asset weights, thus needing a “transfer matrix”   
* Optimization algorithms (in MATLAB): ‘bfgs’, ‘interior-point’, ‘sqp’   
* There are long-term and short-term covariance matrix on the assets   
* Choose different lambda (risk-aversion level) to optimize Sharpe ratio   
* Benchmark mean-variance optimization with minimum variance portfolio   
* Optimization convergence test and starting point check   
##### Model 2:
* Optimization under a set of inequality constraints: active-set method (a two-phase iterative algorithm that provides an estimate of the active set at the solution)   
* For a more complete set of constraints, see Barra Optimizer User Guide   
* More on active-set method: well-suited for “warm starts”, where a good initial estimate of the optimal active set is used to start the algorithm   
* Mean-variance optimization can be re-formulated as maximizing expected returns under the portfolio variance target constraint   
##### Model 3:
* Assume a factor model for the returns in order to estimate the covariance matrix of asset returns (ref. [Computing the Nearest Correlation Matrix](http://eprints.ma.man.ac.uk/232/1/c..._ep2006_70.pdf))   
* The factor model structure helps to simplify the optimization problem, easily implemented in the industrial optimizer Mosek   
* Factor model cover only atomic securities, i.e. does not directly apply to composite assets like indices or ETFs   
* Hedging basket: find the holdings that minimizes the distance to the benchmark portfolio, e.g. optimal basket of ETFs   

### December 8, 2018
#### Development Plan
George and I(Zihan) have discussed briefly in the morning (Saturday). The current focus should be on building good features. When examining a single factor predicting power, let's use the following code (George's [notebook](https://github.com/gzhami/two_sigma_news_sentiments/blob/69e58ea77b29ccb0c9b3dd0dcc45260f32f8fce2/Two%20Sigma%20Competition%20-%20Technical%20Analysis.ipynb) contains more details):

```python
# Calculate the returns and Sharpe ratio of long-short portfolio for a single factor 
def backtest_single_score( score, num_group = 5, offset = 0 ):
    returns = []
    for i in range(offset,len(count_list)):
        try:
            l = partition_rows[i]
            r = partition_rows[i+1]
            stock_ret_i = market_train_df['returnsOpenNextMktres10'][l:r]
            score_i = score[l:r]
            index_i = np.argsort(score_i)+l
            tradeable_ret_i = stock_ret_i*market_train_df['universe'][l:r]
            port_ret_i = np.mean(tradeable_ret_i[index_i[-(r-l)//num_group:]])-np.mean(tradeable_ret_i[index_i[:(r-l)//num_group]])
            returns.append(port_ret_i)
        except:
            pass
    print("Sharpe ratio:",np.mean(returns)/np.std(returns))
    return returns,np.mean(returns)/np.std(returns)
```
Also, we do not need to evaluate correlation among features **yet** because we can't assume the existing features would end up in the final model. Therefore, a good (effective) practice would be development around 25 to 36 decent features. Then we can work on feature selection. Since everyone of us have access to both market data and news data, let's each work on testing various kinds of features and adding them to [a spreadsheet](https://docs.google.com/spreadsheets/d/1-BHDTqMuoEiPcUVuECs1GRsh49JBgNQ0ZOHqxQftMXs/edit?usp=sharing). Please note that we should only add tested features into the spreadsheet.

#### Submission Interface
As for submission, let's submit tomorrow night once, so we know where we are at the leader-board. In addition, by understanding the submission interface better (walking through it once), we would then familiarize ourself with how they are testing our models (trust me, it is not that straightforwards).

-Zihan 


### December 7, 2018
#### Meeting Schedule
##### Alpha (Factor) Model - Classical Smart Beta Approach
* Rank and Demeaning: calculate factor percentile over the universe, convert into z-score, then subtract sector average
* Return Neutralization: because we are forecasting excess return, the dependent variable should be neutralized with respect to universe and sector   
* Sector Distinction: may fit factor model first on universe then on specific sectors, finally average the coefficients (can try 50/50 or 33/67, results not very sensitive to weight)     
* Momentum Calculation: slope of regression of logged price series and t-statistics of slope coefficients of log prices (can also apply to volume)
* Treatment of Multicollinearity: should check the correlation between factors to avoid multicolliearity. Method: set bounds by expert judgement on factor coefficients, LASSO or ridge regression     
* VIF: another check of multicollinearity, VIF too large->unstable estimate->high turnover and low net-cost performance (chosen threshold: 5)      
* Bet Sizing: ideally should weigh each stock in quintile portfolio to the expected bet during alpha testing         
* Factor Timing: can use value spread (Q1 return divided by Q5 return) as a timing factor      
* Alpha Model Assessment: use quintile spread cumulative return to assess the alpha model. This is assessment of the alpha signal, not necessarily indicative of the final portfolio performance
* Information Coefficient: IC measures the relationship between forecasted return and realized return; IR = IC * N, where IR is the information ratio (performance measure for active management) and N is the number of investable assets    
* Other performance measures: rolling hit ratio (frequency of Q1 beating Q5) of quintile spread

##### Portfolio Optimization Model
* Risk Aversion Coefficient (kappa): must be provided by the user, for more details see [Goldfarb and Iyengar (2003)](https://pdfs.semanticscholar.org/716e/3caebc713772e0ded4eeb53b435b8f5646cf.pdf)      
* Limitations of Mean Variance Optimization: unintuitive, highly-concentrated portfolios, input sensitivity, and estimation error maximization    
* Black-Litterman Model is a mitigant to the abovementioned uncertainties, [see reference](https://s3.amazonaws.com/academia.edu.documents/38047019/1990.pdf?AWSAccessKeyId=AKIAIWOWYYGZ2Y53UL3A&Expires=1544212342&Signature=5B0YoiKRO2fh5KHue2xH0w%2BBcGc%3D&response-content-disposition=inline%3B%20filename%3DAsset_Allocation.pdf)     
* Robust Optimization: achieve a more balanced and smoothed portfolio     
* Gaussian Assumption: a key limitation of BL model, could be mitigated by robust optimization or use of other dispersion based risk measures, expected tail loss (ETL) or CVaR    
* Stochastic restarts can be used to protect against solution degeneracy     
* Market Implied Equilibrium Return: difficult for our project. Maybe use historical average return up to testing period   
* Estimation of Covariance Matrix: **to be added**
      


### November 20, 2018
#### Sector Specific Topic (Sense) Modeling

![Development Flow](https://image.ibb.co/eoEpKq/Wechat-IMG92.png)

#### Strategy
Use `subject` or other relevant column information to partition news data into different sectors. For each sector, compute the top `k` topics or senses with highest correlation with high or negative return. Parameter `k` should be optimized later for sharp ratio. Therefore, fix one sector, we now have a topic matrix with each one being a categorical variable. The label is obtained using the diagram on the left. With the topic (sense) matrix, we then start modeling part (CNN, RF, LighGBM, RF whatever). 

#### Optimizations
+ semantic optimization to project words with similar meanings into one bin
+ sector optimization, there could be multiple ways to dividing sector and we can increase our feature dimensions with more potential predictors. 

### Reference:
[Bloomberg Events Driven Feeds](https://data.bloomberglp.com/promo/sites/12/775406973_EDFDemystifyingNewsFeedWhitepaper.pdf?elqTrackId=43c75447041a4eb0847f078e58dbf7b4&elqTrack=true)

-Zihan

#### Sandy's work until Nov. 29:
* Split the 10-day forward looking returns into 3 classes, which are reasonably evenly distributed
* For every stock's daily data, come up with a systematic way to construct feature vectors of fixed length
#### Papers mentioned in the meeting (George):
* Bun, J., Bouchaud, J.P. and Potters, M., 2017. Cleaning large correlation matrices: tools from random matrix theory. Physics Reports, 666, pp.1-109.
* Lopez de Prado, M., 2016. Building diversified portfolios that outperform out-of-sample.
* Morokoff, W., 1998. The Brownian bridge em algorithm for covaraince estimation with missing data. Journal of Computational Finance, 2, pp.75-100.
#### George's recommended research papers:
* Khedr, A.E. and Yaseen, N., 2017. Predicting stock market behavior using data mining technique and news sentiment analysis. International Journal of Intelligent Systems and Applications, 9(7), p.22.
* Ding, X., Zhang, Y., Liu, T. and Duan, J., 2016. Knowledge-driven event embedding for stock prediction. In Proceedings of COLING 2016, the 26th International Conference on Computational Linguistics: Technical Papers (pp. 2133-2142).
* Leinweber, D. and Sisk, J., 2011. Event driven trading and the'new news'.   
#### Other references worth attention:
* (Survey) Nassirtoussi, A.K., Aghabozorgi, S., Wah, T.Y. and Ngo, D.C.L., 2014. Text mining for market prediction: A systematic review. Expert Systems with Applications, 41(16), pp.7653-7670.
* (Survey) De Fortuny, E.J., De Smedt, T., Martens, D. and Daelemans, W., 2014. Evaluating and understanding text-based stock price prediction models. Information Processing & Management, 50(2), pp.426-441.
* Ding, X., Zhang, Y., Liu, T. and Duan, J., 2015, July. Deep learning for event-driven stock prediction. In Ijcai (pp. 2327-2333).
* Ding, X., Zhang, Y., Liu, T. and Duan, J., 2014. Using structured events to predict stock price movement: An empirical investigation. In Proceedings of the 2014 Conference on Empirical Methods in Natural Language Processing (EMNLP) (pp. 1415-1425).
* Xie, B., Passonneau, R.J., Wu, L. and Creamer, G.G., 2013. Semantic frames to predict stock price movement.   
#### Criteria for selecting the papers:
* Relevant dataset: all these papers use Thomson Reuters news data
* Up-to-date: these are latest papers on this topic
* Viability: these papers provide detailed description of the modelling procedure
* Methodology: these papers utilize (modified version of) standard NLP methods, esp. topic modelling and embedding.

### November 6, 2018
Read documents on applying NLP and sentiment analysis to ECB statements (APG-JPM co-creation). Should also be useful for Equity Research.

### October 31, 2018

Please checkout my jupyter notebook for details. First, `git pull` from master. Second, place your data into the root directory of the project folder. Third, run all the code. Some of the visualizations are done using `plotly` therefore, make sure you have all necessary packages installed. Two key findings from EDA: 1. we need to take care of the life span of asset. 2. we need to remove outliers. 3. exploring sense embedding or topic modeling for sentiment driven strategy. 

-Zihan

### October 28, 2018

The final response is to predict returnsOpenNextMktres10. It's not about direction, but about timing.

**Exploratory data analysis** ([see this notebook](https://github.com/gzhami/two_sigma_news_sentiments/blob/master/Two%20Sigma%20EDA%20by%20George.ipynb)).   
Below are the key findings/points to discuss.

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
* update: Sequence number of this alert/take in this story—set to 1 for the first and incremented by 1 for each subsequent alert/take in the story. This can help determine if the item is the second alert or third update to a story, for example.
* [headlineTag](https://customers.reuters.com/community/fixedincome/hints/headline.aspx) would be useful for weighting different news.
* alerts only have headline, so the "bodySize" of alerts are zero.
* Some news feed mentions many companies (up to 43). For example, [U.S. research roundup](https://www.reuters.com/article/research-us-idUSL3N12U3BS20151030), where analyst recommendations are summarized in one article. In this case, however, it is not possible to include all the company names in the headline.
* The majority (94.5%) of news are about specific companies rather general economy situation.
* Topic codes are useful for **classifying news feeds**. For detailed information, see [Reuter Codes](https://customers.reuters.com/training/trainingCRMdata/promo_content/ReutersCodes.pdf) and [Topic Codes](https://liaison.reuters.com/tools/topic-codes).
* The majority of news feed mentions relevant assets either at beginning or in the end. The indicates that we **CANNOT** use a linear form of "firstMentionPosition", but should conduct some transform.
* The sentimentClass is **quite balanced**, with negative, neutral, positive counts: 2813011, 2899088 and 3616651.
* The "relevance" measure has a correlation of 60.72% with the relevant ratio, defined as “sentimentWordCount" divided by "wordCount".
* Novelty data have very long right tail and are non-normal. We need to refer to its detailed information to see if any kinds of transformation is needed. 

**Literature**    
I found the following two references very helpful, both written by Thomson Reuter lead research scientist Jacob Sisk: [Event Driven Trading and the "New News"](https://www.researchgate.net/profile/David_Leinweber2/publication/270123632_Event-Driven_Trading_and_the_New_News/links/00b49514bc8da711c3000000/Event-Driven-Trading-and-the-New-News.pdf) and Chapter 6 "Relating news analytics to stock returns" of [Handbook of News Analytics in Finance](https://s3.amazonaws.com/academia.edu.documents/42537136/News_Analytics_in_Finance_2011.pdf?AWSAccessKeyId=AKIAIWOWYYGZ2Y53UL3A&Expires=1540761112&Signature=EPwalYGni06m6PdX4lf0XGMnzoU%3D&response-content-disposition=inline%3B%20filename%3DNews_Analytics_in_Finance_2011.pdf#page=177).    
Most importantly, these papers discuss the same measures in our dataset, for example: **News Intensity** ("volume" in our data), **Relevance, Sentiment and Novelty**. So please take some time to read these articles.
**Detailed definition of Reuters news feed** can be found on pp.25 - pp.29 in the book.    
Other interesting topics in the book are:    
* pp.25: description of how topic code lists are formed using concentration of words.    
* pp.102: using Monte Carlo to determine the significance of t-statistics in event studies. Should be useful in ruling out false positives.   
* pp.163: Portfolio simulation in calendar days.     
* pp.170: Future research directions which are not fully exploited: (1) **sentiment surprise** (people take a long time to process complex and ambiguous new information, 'surprise' sentiment changes should induce sufficient cognitive dissonance to justify a hunt for alpha); (2) **topic codes** (a reasonable hypothesis that people pay more or less attention to more or less popular products, and have differing reactions to stories of differing product types); (3) **story linkage** (build classifiers for news that is self-consistent with respect to bullish or bearish sentiment about a given stock, vs. news that induces confusion in its readers as it unfolds).    
* pp.219: discussion of news flow (timeliness, independece, etc.)   
* pp.224: **designing a trading strategy** (need further investigation).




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