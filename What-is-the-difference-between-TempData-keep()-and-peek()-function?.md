TempData is used to preserve the data for next request, TempData uses **TempDataDictionary** where every data read, will be marked as available for deletion, **keep()** and **peek()** both are used to retain data, the only difference is, keep() will be used to retain data that has been marked for deletion (Read and Keep), whereas peek() will be used where you want to read data without marking it for deletion. 

Example:
````
@TempData["MyData"];
TempData.Keep("MyData"); // here we are reading it first after that unmarking it using
keep.stringstr = TempData.Peek("Td").ToString(); //here we are reading without marking it for deletion.
````