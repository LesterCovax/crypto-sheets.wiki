

### Disclaimer:
This guide is in "progress" and not "The Official CryptoSheets guide", just an example of what you can do to track your coins using CryptoSheets script.
I used the CryptoSheets v1.0, but unless the code change radically, you should be fine using future versions.
Diferent people has different preferences and requirements, but wanted to contribute to this project in something,  since Im not Developer, crypto expert or Tax advisor...

Before we continue, I wanted to say thanks to saitei/seishi for start this project and all the geeks around the [Github](https://github.com/saitei/crypto-sheets) and [Subreddit](https://www.reddit.com/r/cryptosheets/) for helping converting this script as good as is getting!!


***



1. If you have followed the [CryptoSheets Readme](https://github.com/saitei/crypto-sheets/blob/master/README.md) you will end up with a spreadsheet and these 2 Sheets; `Rates` and `Wallets`



![Initial state](https://i.imgur.com/9LTlQkr.png)



2. Lets now create our new Portfolio tracker

![New sheet](https://i.imgur.com/Ck3mlLO.png)


![Portfolio](https://i.imgur.com/t3QOjI8.png)



3. First, add the titles. I like to keep record of the following things, but I think following this guide you would be able to track other elements like marketcap, total supply etc...

`Coin / Symbol / Exchange / Quantity / Initial Date / Initial price / Current Price / Initial Return / Current Return / Gain Value / Gain Percent / Change 1h / Change 24h / Change 7d`

![Titles](https://i.imgur.com/fEfMqdz.png)



4. Lets start adding the manual part of our portfolio:
Add the Currency name (Makse sure you dont add any space or anything, since we will use it later for our `VLOOKUP` formulas), Exchange/wallet where you keep them, the quantity and the initial date and price you got them:

![Imgur](https://i.imgur.com/kVtnkze.png)



If you use the wallet sheets, you can use it to get Quantity directly from your Wallets sheet:

`Wallets!B4`

![Imgur](https://i.imgur.com/7tiJafk.png)




5. Now, lets start adding the Data from the our autopopulated sheet "Rates".
I will start adding the Symbol of the coins using `VLOOKUP` formula, so if you get new coins, you just add the symbol into the first column and Google Sheets will do the rest

`=VLOOKUP(A2,Rates!B1:R16,2,FALSE)`

As you can see, we are doing a search of A2 [Bitcoin] into Sheet Rates for the cells from B1 to R16 (you could just set Z99 as end point as long as the text we are looking for is inside that range) and we get the column 2 of this search [BTC]

As you can see, is the column 2 since our search range starts in column `B`

![Imgur](https://i.imgur.com/uZvv14I.png)


![Imgur](https://i.imgur.com/lPBrAMO.png)


Now we do the rest of the coins symbols changing [A2] for the Cell number of the coin:

`=VLOOKUP(A2,Rates!B1:R16,2,FALSE)`

`=VLOOKUP(A3,Rates!B1:R16,2,FALSE)`

`=VLOOKUP(A4,Rates!B1:R16,2,FALSE)`

`=VLOOKUP(A5,Rates!B1:R16,2,FALSE)`

`=VLOOKUP(A6,Rates!B1:R16,2,FALSE)`

`[...]`


This should be the result

![Imgur](https://i.imgur.com/Q9HnPlw.png)


Double check the formula when you copy paste from previous cells, since I found out that the formula will change the search range in doing so.




6. Lets add now the current prices. We will use the same `VLOOKUP` formula, but changing the column numer we want as result from 2 to 4:

`=VLOOKUP(A2,Rates!B1:R16,4,FALSE)`

`=VLOOKUP(A3,Rates!B1:R16,4,FALSE)`

`=VLOOKUP(A4,Rates!B1:R16,4,FALSE)`

`=VLOOKUP(A5,Rates!B1:R16,4,FALSE)`

`=VLOOKUP(A6,Rates!B1:R16,4,FALSE)`


`[...]`

![Imgur](https://i.imgur.com/7oQnctY.png)




7. Since we have the formula really fresh.. lets do the rest of them and populate the columns `Change 1h / Change 24h / Change 7d`
We just need to change again the Column number we get as result of or `VLOOKUP` formula

`=VLOOKUP(A2,Rates!B1:R16,11,FALSE)`

`=VLOOKUP(A3,Rates!B1:R16,11,FALSE)`

`=VLOOKUP(A4,Rates!B1:R16,11,FALSE)`

`=VLOOKUP(A5,Rates!B1:R16,11,FALSE)`

`=VLOOKUP(A6,Rates!B1:R16,11,FALSE)`

`[...]`


![Imgur](https://i.imgur.com/2VpEM9d.png)




`=VLOOKUP(A2,Rates!B1:R16,12,FALSE)`

`=VLOOKUP(A3,Rates!B1:R16,12,FALSE)`

`=VLOOKUP(A4,Rates!B1:R16,12,FALSE)`

`=VLOOKUP(A5,Rates!B1:R16,12,FALSE)`

`=VLOOKUP(A6,Rates!B1:R16,12,FALSE)`

`[...]`




`=VLOOKUP(A2,Rates!B1:R16,13,FALSE)`

`=VLOOKUP(A3,Rates!B1:R16,13,FALSE)`

`=VLOOKUP(A4,Rates!B1:R16,13,FALSE)`

`=VLOOKUP(A5,Rates!B1:R16,13,FALSE)`

`=VLOOKUP(A6,Rates!B1:R16,13,FALSE)`

`[...]`



![Imgur](https://i.imgur.com/BU3q5ci.png)


8. We can add now some colour to this part with Conditional formating

![Imgur](https://i.imgur.com/dQCClam.png)
![Imgur](https://i.imgur.com/hwDcd5g.png)
![Imgur](https://i.imgur.com/lcpNU8W.png)

I recommend you to play with the different colours and numbers, since everybody has different taste and idea of what should be Red or just Orange


9. We can now start calculating Gains and percentages:



Initial Return

`=D2*F2`

`=D3*F3`

`=D4*F4`

`=D5*F5`

`[...]`

![Imgur](https://i.imgur.com/Khq3Jzg.png)


Current Return

`=D2*G2`

`=D3*G3`

`=D4*G4`

`=D5*G5`

`[...]`

![Imgur](https://i.imgur.com/7Wsgnir.png)



Gain Value


`=I2-H2`

`=I3-H3`

`=I4-H4`

`=I5-H5`

`[...]`


![Imgur](https://i.imgur.com/zDHjmTT.png)


Gain Percent


`=(I2/H2)-1`

`=(I3/H3)-1`

`=(I4/H4)-1`

`=(I4/H4)-1`

`[...]`


![Imgur](https://i.imgur.com/zDHjmTT.png)

Format the Percent as Percent number and you can also edit the number to decrease the decimal places and set number as Dollars (or your favourite FIAT)

![Imgur](https://i.imgur.com/BTqDEpw.png)

![Imgur](https://i.imgur.com/vz3raCE.png)

![Imgur](https://i.imgur.com/O8dVIn4.png)



Looking better right?


![Imgur](https://i.imgur.com/8o5TVJl.png) 


Add now some totals:

![Imgur](https://i.imgur.com/SXgOmfX.png)


And voila!!

![Imgur](https://i.imgur.com/UAMo78B.png)


10. If you are like me, you need to know how current the prices are, so lets add a nice formula to see how old the prices are:
(Please, check the [CryptoSheets Readme](https://github.com/saitei/crypto-sheets/blob/master/README.md) to learn how to setup the different triggers and keep your information updated)

Lets first merger few cells so we can write what we want there:

![Imgur](https://i.imgur.com/gz0Jvnu.png)

Now, add the following formula:
(Im using just using the iformation about when was last time the price was updated for Bitcoin, but you can use any of them, they should be updated by CoinmarketCap API at a similar rate)


`=CONCATENATE("Prices Updated ",round((NOW()-(Rates!O2/86400+date(1970,1,1)))*24*60), " Minutes ago")`

 The calculation we are doing here is convert the Epoch date we get from CoinmarketCap to a normal Date and the we subtract the current date `NOW` to leave us just the difference in minutes. The `CONCATENATE` function, is just there to allow us to add normal Text and our formula

![Imgur](https://i.imgur.com/xKJUBJL.png)


* Since the time from coinmarketcap are set in GMT+0, so you will need to set the spreadsheet settings ("File menu" -> "Spreadsheet settings" to that timezone:

![Imgur](https://i.imgur.com/Bu53yfZ.jpg)


11. If you want to have more control about how often the script is excuted, [iKrazy](https://github.com/iKrazy) added a refresh buttom as a solution (so Im stealing it.. :P):

Go to Insert -> Drawing

![Imgur](https://i.imgur.com/0ZhbiFG.png)

Select a Shape of your liking for our new Refresh buttom

![Imgur](https://i.imgur.com/82eDj7x.png)

![Imgur](https://i.imgur.com/ILFt4lS.png)

Now, add a Text to it:

![Imgur](https://i.imgur.com/gzoESHY.png)


Save and close
![Imgur](https://i.imgur.com/Uw9Jv6b.png)

We have now to add the script. So click in the button and click in the 3 little dots on the right:

![Imgur](https://i.imgur.com/VYltx8H.png)

Select the option Assign Script and just add `getData` to it

![Imgur](https://i.imgur.com/U7ml2h8.png)

![Imgur](https://i.imgur.com/NO8uiKL.png)


Now, every time to click in our refresh button, the script will be executed:

![Imgur](https://i.imgur.com/WyR0IVV.png)



12. Using the information from our portfolio, we can create some nice graphics to show the total FIAT you have for each coin or the Portfolio Percent of each coin.

For that, I created a small summary of what I have using the current portfolio, so will be automatically update once I change the main one, only need to add anything if Im getting a new coin.

First, add the titles and lets take the Name/Symbols from the Rates sheet:

Names

`=Rates!B2`

`[...]`

Symbol

`=Rates!C2`

`[...]`


![Imgur](https://i.imgur.com/zYFFTt9.png)
![Imgur](https://i.imgur.com/GKQcJzD.png)



Add the prices using similar formula we used previously,

`=VLOOKUP(A15,Rates!B1:R17,4,FALSE)`

`=VLOOKUP(A16,Rates!B1:R17,4,FALSE)`

`[...]`

![Imgur](https://i.imgur.com/QrwbXDF.png)

For the Quantity, I use `SUMIF` function and searching for the symbol as you can see below:

`=sumif(B2:B7,B15,D2:D7)`

![Imgur](https://i.imgur.com/ZMpWaPw.png) 

We calculate the Value of each coin with a simply multiplication:

![Imgur](https://i.imgur.com/5igg46Y.png)

And the Percent dividen the Value of each coin for the Total Value of our portfolio

`=F15/I8`

`=F16/I8`

`[...]`


![Imgur](https://i.imgur.com/d8oUBrk.png)

Remember to set the percent column with correct format

![Imgur](https://i.imgur.com/5pq5bWa.png)

![Imgur](https://i.imgur.com/37PFHil.png)


13. To create the Graphics, select the columns you need and go to Insert menu and Chart option:

First, lets create a Pie Chart for the Coin percents


![Imgur](https://i.imgur.com/qFcMiD0.png)

![Imgur](https://i.imgur.com/aaQHm5C.png)

![Imgur](https://i.imgur.com/ycxhPDA.png)

![Imgur](https://i.imgur.com/Vtpq5Cb.png)


Now, lets just create a simple chart to see the Total value of each coin using columns Name and Value:

![Imgur](https://i.imgur.com/0cyoCJC.png)

![Imgur](https://i.imgur.com/AFpxTMz.png)

![Imgur](https://i.imgur.com/3X7Aasp.png?1)


After playing around with the Chart options and taking out the gridlines

![Imgur](https://i.imgur.com/HXkl2cB.png)


this is how the portfolio looks like:

![Imgur](https://i.imgur.com/K4vyirW.png)


Really hope it was useful for any of you!!




## What's Next?

* Once we have Historic values, will try to add nice graphics with that information

* Convince Stephen Fry to do a video of himself narrating and following the steps of this guide
