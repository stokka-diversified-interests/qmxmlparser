# qmxmlparser
XML Parser and test programs for QM/Pick

I ended up writing an XML parser for QM. I'm sure it will work with other
flavors of mv as well as long as they support objects.
 
It was my first work with objects in QM and it's a bit clunky, but it does
work. I have done a lot of c++/C#, etc programming.
 
I wanted to share these programs with you all just in case they would be of
value to anyone else.
 
xmlobject - the main class that represents an XML element
parse.xml - a recursive subroutine that will take an XML document or XML
element and parse it into individual xmlobjects that can be worked with
more easily
test - a program to demonstrate it all
 
 
You will want to create a GEN.INCLUDE program which is simply...
 
DIM USR.ARGUMENTS(100)
DIM GEN.ARGUMENTS(100)
 
as they are referenced in the parse.xml code. OR you can remove all these
references, they are inherent to our architecture and don't do anything in
parse.xml or xmlobject.
 
There is a bunch of debugging built in. If you set debugging to true (1)
in the test program, you can see the output as the system parses the xml
document, in case you nerd out that way...
 
enjoy!
 
In Christ,
 
John R. Stokka
515-707-7106
