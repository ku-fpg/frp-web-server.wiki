

````
do 
   sub :: Event Value <- listenForPOST "..."
   
   -- If the contents of the file changes, the webpage dynamically changes.
   idx :: Behavior Text <- readFile "index.html"
   webPage "index.html" idx

OR
  readFile "index.html" >>= webPage "index.html"

```
   
