# Project bel2bioc-converter
* Task: http://www.biocreative.org/tasks/biocreative-v/track-4-bel-task/

### BEL documentation:
http://kitt.ifi.uzh.ch/kitt/fabio/PROJECTS/BC2015-BEL/BEL/BEL%20V1.0%20Language%20Overview.pdf

### BEL site:
http://www.openbel.org/

### BEL language structure (w/ visualization):
http://wiki.openbel.org/display/BLD/Language+Structure

### BEL is formally defined as an ANTLR grammar (Extended Backus-Naur
Form), but we also have a
Ragel<http://www.colm.net/open-source/ragel/> finite state machine
definition.
Possible tools to create a compiler:
* kwParsing:http://gadfly.sourceforge.net/kwParsing.html
* pyPEG:http://fdik.org/pyPEG/kwParsing:
* PLY: http://www.dabeaz.com/ply/
* http://www.dalkescientific.com/writings/NBN/parsing_with_ply.html
* http://www.dabeaz.com/ply/ply.html

### ANTLR EBNF
<https://github.com/OpenBEL/openbel-framework/blob/master/docs/belscript/grammar/BELScript.g>

### Ragel definitions
<https://github.com/OpenBEL/bel.rb/tree/master/lib/bel/ragel>

### BEL Language Structure
<http://wiki.openbel.org/display/BLD/Language+Structure>
Existing BEL 2 something converter?
* GSOC 2014 projects: http://www.linuxfoundation.org/collaborate/workgroups/gsoc/gsoc-2014-openbel-projects
* BEL to SMBL: http://wiki.openbel.org/display/GSC/Convert+BEL+to+SBML (work-in-progress; is there code?)
* BEL to BioPAX: http://wiki.openbel.org/display/GSC/Convert+BEL+to+BioPAX (dito)