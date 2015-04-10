Welcome to the NHLAnalyzer wiki!

I wrote this...sadly because I feel like the Pittsburgh Penguins are amazing at losing hockey games when they have a 3 goal lead.  I wanted to see how accurate that really was, but getting that information proved to be difficult.  I wrote this tool which is broken down into 2 parts -- since the scraping of data takes a while and the data itself can be analyzed in many different ways.

The first part is the NHL website scraper.  (apologies to NHL.com for pounding their site with HTML requests as it scrapes the necessary data!).  To scrape, I used the [HTML Agility Pack](https://htmlagilitypack.codeplex.com/). I've checked in to the sources the data that this scrape produces for the analysis I wanted to do.  You can find that [here](https://github.com/ericbram/NHLAnalyzer/blob/master/stats.xml).

The second part is the analysis.  This takes the input file from the scraper and produces analysis on it.  In my case, I wanted to see how the Penguins fared both when up by 3 goals (at any point in the game) and down by 3 goals (at any point in the game).  The output is currently just a list of goal differentials by season (where a negative goal differential is a loss, positive is a win, and 0 is a tie--shootout win/loss isn't accounted for).  In addition, I noticed later that playoffs weren't picked up by the scraper.  If I ever get interest in this again, I'll see why not, though I imagine playoffs are on a different page on the NHL website.

Oh.. you wanted my results!?  Well, turns out the Penguins aren't as bad as I thought at winning 3-goal-lead games, haha:

### For +3 goal leads (at any point in the game)
`Season:  2007 - 2008`
`Final Differential of -1:  1`
`Final Differential of 0:  1`
`Final Differential of 2:  4`
`Final Differential of 3:  6`
`Final Differential of 4:  2`
`Final Differential of 5:  2`
`Final Differential of 6:  2`
`Season:  2008 - 2009`
`Final Differential of -2:  1`
`Final Differential of -1:  1`
`Final Differential of 0:  1`
`Final Differential of 1:  1`
`Final Differential of 2:  3`
`Final Differential of 3:  12`
`Final Differential of 4:  2`
`Final Differential of 5:  2`
`Final Differential of 7:  1`
`Season:  2009 - 2010`
`Final Differential of -1:  2`
`Final Differential of 1:  2`
`Final Differential of 2:  2`
`Final Differential of 3:  11`
`Final Differential of 4:  2`
`Final Differential of 5:  3`
`Final Differential of 6:  1`
`Season:  2010 - 2011`
`Final Differential of 0:  1`
`Final Differential of 1:  1`
`Final Differential of 2:  2`
`Final Differential of 3:  11`
`Final Differential of 4:  4`
`Final Differential of 5:  2`
`Final Differential of 7:  1`
`Season:  2011 - 2012`
`Final Differential of 1:  1`
`Final Differential of 2:  7`
`Final Differential of 3:  15`
`Final Differential of 4:  3`
`Final Differential of 5:  2`
`Final Differential of 7:  1`
`Season:  2012 - 2013`
`Final Differential of 2:  3`
`Final Differential of 3:  6`
`Final Differential of 4:  2`
`Final Differential of 5:  2`
`Season:  2013 - 2014`
`Final Differential of 1:  2`
`Final Differential of 2:  2`
`Final Differential of 3:  13`
`Final Differential of 4:  6`
`Season:  2014 - 2015`
`Final Differential of -1:  1`
`Final Differential of 0:  1`
`Final Differential of 2:  5`
`Final Differential of 3:  7`
`Final Differential of 4:  3`
`Final Differential of 5:  4`


### For 3 goal deficits (at any point in the game)
`Season:  2007 - 2008`
`Final Differential of -6:  1`
`Final Differential of -4:  2`
`Final Differential of -3:  9`
`Final Differential of -2:  2`
`Final Differential of 0:  1`
`Season:  2008 - 2009`
`Final Differential of -5:  1`
`Final Differential of -4:  3`
`Final Differential of -3:  7`
`Final Differential of -2:  1`
`Final Differential of 0:  1`
`Final Differential of 1:  2`
`Final Differential of 2:  1`
`Season:  2009 - 2010`
`Final Differential of -5:  1`
`Final Differential of -4:  4`
`Final Differential of -3:  10`
`Final Differential of -2:  1`
`Final Differential of -1:  1`
`Season:  2010 - 2011`
`Final Differential of -6:  1`
`Final Differential of -4:  1`
`Final Differential of -3:  9`
`Final Differential of -2:  2`
`Final Differential of -1:  1`
`Season:  2011 - 2012`
`Final Differential of -4:  3`
`Final Differential of -3:  3`
`Final Differential of -2:  6`
`Final Differential of -1:  2`
`Final Differential of 0:  1`
`Season:  2012 - 2013`
`Final Differential of -5:  1`
`Final Differential of -3:  4`
`Final Differential of -2:  2`
`Final Differential of 1:  1`
`Season:  2013 - 2014`
`Final Differential of -5:  1`
`Final Differential of -4:  5`
`Final Differential of -3:  5`
`Final Differential of -1:  2`
`Final Differential of 0:  1`
`Season:  2014 - 2015`
`Final Differential of -5:  2`
`Final Differential of -4:  3`
`Final Differential of -3:  9`
`Final Differential of -1:  1`