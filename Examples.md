

````
do 
   subEvent :: Event Value <- listenForPOST "..."
   subBeh   :: Beh Value <- switch "{}" subEvent

   let correct :: Value -> Bool

   correctSubBeh <- fmap correct subBeh

   -- If the contents of the file changes, the webpage dynamically changes.
   idx :: Behavior Text <- readFile "index.html"
   webPage "index.html" idx
     (OR readFile "index.html" >>= webPage "index.html")

   let sub :: [Beh Bool] -- All submissions

   ler fold :: [

   -- How many people have submitted?
   summary :: Behavior Int -> foldr (+) 0 (fmap (\ b -> if b then 1 else 0

```
   
