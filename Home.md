
 Script to download Block Group Level Census Data [returns data frame]
 requires Census API key
 Example call:


 hhsize_BG <- getCensusData(name = "sf1", 	
                            vintage = 2010, 	
                            key = api_key, 	
                            vars=c("H0130001", "H0130002", "H0130003", "H0130004", "H0130005", "H0130006", "H0130007", "H0130008"), 	
                            region = paste("block+group:", "*", sep = ""),	
                            regionin = paste("state:", STATE_FIPS, "+county:01", sep = ""))

 region and regionin can be modified to access data at different geographic level
 Census API reference:
 http://api.census.gov/data/2010/sf1/variables.html
 http://api.census.gov/data/2010/sf1/examples.html
 https://github.com/hrecht/censusapi [censusapi package, works for County level data]
