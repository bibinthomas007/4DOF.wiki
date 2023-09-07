### Download a desired model for solidworks from internet ( using solidworks version 2019)
## Need to make the multi body part into assambly of solid body(for making links on urdf)

1. Ensure You're in the Right Environment:
The "Combine" feature is available in the "Part" environment. Ensure you're not in an assembly or drawing environment.
2. Right-click on a part which you want to combine with another part and click Open Part.
3. Again go to the assembly and follow the step 2

4. Now open 1 part and insert the newly opened part into it, and search for combine option or Go to Insert > Features > Combine.
[Check the Bodies:
The "Combine" feature works with solid bodies. Ensure you have at least two solid bodies in your part to combine.
If you're trying to combine surfaces, you'll need to use the "Knit" feature instead.

If cobine option is grayed out, it means the conditions aren't met to use the feature.]

##Main steps

1) After making each of the link as a solid body assamble it.
2) Each revalute joint should have an concentric and a coincidient mate.
3) Give limits to joints if needed using advanced mate option
4) Go to export as urdf from file
5) Give the links in a hirarchical order.


