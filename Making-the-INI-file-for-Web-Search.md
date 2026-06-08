Step 1: open Notepad or Notepad++ or any other text editor on your system and create the ini file you can name it whatever you want but its recommended to have at most a 50 character name

Step 2: at the very top of the file type [MAIN] exactly with no other spaces or characters 

Step 3: on the next line type url = then the site name and the format used for queries EXAMPLE https://google.com/search?q= NOTE: If the site your using doesn't format queries like that then it may or may not support SearchTerm 

Step 4: on the line after that type space_formatting = the character used for formatting spaces Example (%20, +) this is crucial as then SearchTerm Doesn't know how to add spaces in mutli word queries

Step 5: now go 2 lines down and type [META] then add a new line

Step 6: then type name = The Site Name Here as this will tell SearchTerm what to call the site 

Your ini file should look like [this example](https://github.com/Sheredwolf87/SearchTerm/blob/main/example.ini)