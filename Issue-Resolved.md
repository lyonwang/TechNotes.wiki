1. 在SSDT database project中使用Add Reference加入的Assembly來Create Function
``` 
需要在Reference中Assembly的Properties中選擇Model Aware(模型感知)中設定為True，這樣SSDT才會幫你建立Create assembly的sql file，這樣才能在專案中其他sql file中參考到
```