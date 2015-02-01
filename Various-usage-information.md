_Note: All information is preliminary._
* parseToCLI.rb output color code removal using **sed** for redirection to file:  
   `ruby parseToCLI.rb random20.bel | sed 's/\x1b\[[0-9;]*m//g' > random20_parsed.out`