Welcome to the trading wiki!

    json = {
        'backtest': {
            'start_date': "2013-01-01", (choices 2000-01-01 to 2014-12-01)
            'end_date': "2014-01-01",
            'initial_balance': 1000000,
            'frequency': 12, (the more frequent, the longer backtest will take, upper limit == 252)
            'num_holdings': 2, (must be >= 1)
            }, 
        'algorithm': {
            'name' : 'Test',
            'sma': [{
                'behavior': 'buy', # or sell
                'period1': 2, 
                'period2': 50,
                'range': (0.1,0.2),
                'appetite': 5
                },{
                'behavior': 'buy', # or sell
                'period1': 2, 
                'period2': 50,
                'range': (0.8,0.9),
                'appetite': 50
                }],
            'volatility': [{
                'behavior': 'sell', # or sell
                'period': 15,
                'appetite': 100,
                'range': (0.1,0.2),
                }],
            'covariance': [{
                'behavior': 'buy',
                'benchmark': 'ACE',
                'period': 15,
                'appetite': 200,
                'range': (-1.0,0.2), (if null, upper bound == 1000000000, lower bound = -1000000)
            }],
            'PE' : [{}],
            'thresholds': [{
                'behavior' : 'buy', (choices: price,sector,industr)
                'price' : (0,100), (range)
                # 'sector' : {'include': ['Healthcare','Biotechnology']}, (choice: include or exclude)
                # 'industry': {'include', 'exclude': ['Asset Management']}
                }],
            'diversity': [{
                'behavior' : 'sell',
                'num_sector': 2, (upper bound for number of sector/industry you allow in portfolio)
                'num_industry': 1,
                }],
            'event': [{ (example: If GOOG 600 > close > 650 --> Buy)
                'behavior' : 'buy', (choices : buy,sell)
                'stock': 'GOOG', (must be valid stock symbols)
                'attribute': 'close', (choices : open,high,low,close,volume)
                'range': (600,650),
                'appetite': 300
                }]
            }
        }