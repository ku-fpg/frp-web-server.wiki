

````
do 
   subEvent :: Event Value <- listenForPOST "..."
   subBeh   :: Beh Value <- switch "{}" subEvent

   -- If the contents of the file changes, the webpage dynamically changes.
   idx :: Behavior Text <- readFile "index.html"
   webPage "index.html" idx
     (OR readFile "index.html" >>= webPage "index.html")

   let sub :: [Event Value] -- All submissions

   -- How many people have submitted?
   summary :: Behavior Int -> 

```
   
