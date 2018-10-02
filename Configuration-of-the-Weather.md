## Configuration of the Weather
Go to the web page: https://www.yahoo.com/news/weather/, click in **Change Location** and choice your location.

![info01](https://user-images.githubusercontent.com/9018264/46377152-36080e80-c66e-11e8-8133-5d19dde6237e.png)


In next page, copy the ID of the location which is in the url of the page:

![info02](https://user-images.githubusercontent.com/9018264/46377153-37393b80-c66e-11e8-9618-60eecdb9232c.png)

Open the file **~/.conky/SimplecOne/conkyrc1**, go to the line 48 and search by woeid and replace the numbers between %3D and %20 by your ID previously copied.

![info03](https://user-images.githubusercontent.com/9018264/46377163-3bfdef80-c66e-11e8-8d8f-fcad534b74e3.png)