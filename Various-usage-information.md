_Note: All information is preliminary._
* parseToCLI.rb output color code removal using **sed** for redirection to file:  
   `ruby parseToCLI.rb foo.bel | sed 's/\x1b\[[0-9;]*m//g' > foo.txt`