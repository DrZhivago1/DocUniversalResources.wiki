WIP PAGE



What is required for a mod to become compatible?

1)
Add a `loadAfter` rule in the About.xml.  

2)
Add mod `packageID` to the DUR resource whitelist for any applicable resources.  

3)
Create a new Operation.  
Must search for `packageID`, then conditionally replace the `Graphics`, then `Remove` the original resource.  
This can be done by copy/pasting a current patch and replacing the relevant info within it.  
Some mods require more nodes to be added or replaced.  

4)
Add the original resource `defName` to every single `Universal ___ Replacements` Operation.  
Copy the format, it will be either `text()="___"` or `self::___` at the end of each patch.  
Not every operation is required for every mod, but a failed patch is better than a missed one.  